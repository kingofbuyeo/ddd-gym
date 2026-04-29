[STEP 3: PR 초안]

# Week3 PR 초안 — 숙박 예약 도메인 통합 정리

## 요구사항
- **링크/파일**:
  - `step1_requirements/requirement_card.md` (요구사항 카드)
  - `step1_requirements/ddd_analysis.md` (DDD 분석)
  - `step2_validation/scenario.md` (Given/When/Then 시나리오 7건)
  - `step2_validation/test.md` (테스트 케이스 10건)
  - `step3_integration/question_log.md` (Week3 통합 Q&A 13건)
  - 코드: `accommodation-booking-service/`, `accommodation-booking-web/`
- **요약**: 숙박 예약 서비스를 3개 컨텍스트(예약·숙소·결제)로 분해하고, 선점→결제 확정→체크인/체크아웃 흐름과 고객 취소 시 페널티 차감 환불 흐름까지 BE/FE 동작 가능 형태로 구현. Week3에서 5개 영역 질문 루프로 약점을 드러내고 핵심 결정을 확정함.

---

## 설계 요약
- **컨텍스트**:
  - **예약(Booking)**: BookingOrder Aggregate, 상태 전이(REQUESTED → CONFIRMED → CHECKED_IN/OUT, 또는 CANCELLED/EXPIRED) 관리. 환불 금액 계산 책임 보유.
  - **숙소(Accommodation)**: Accommodation/Room Aggregate, Redis 기반 선점 키 단일 관리, `AccommodationOperationPolicy` (선점 TTL + 취소 페널티 정책) 소유, 페널티 비율 산출만 담당.
  - **결제(Transaction)**: Transaction Aggregate, append-only TransactionDetail 원장. 고객 취소 시 `cancelWithPenalty` → `FULLY_CANCELLED` 단일 전이.
- **이벤트 (모두 kafkaPartitionKey = bookingOrderId)**:
  - `TransactionCompletedEvent` — 숙소가 수신 (선점 확정 + BookingConfirmed 발행)
  - `BookingConfirmedEvent` — 예약이 수신 (status CONFIRMED 전이)
  - `SchedulePreemptionExpiredEvent` — 예약이 수신 (status EXPIRED 전이)
  - `TransactionFullyRefundedEvent` — 예약이 수신 (status CANCELLED 전이 + 선점 해제)
  - `TransactionCancelledEvent` — 시스템 자동 환불(EXPIRED 후 결제 도착) 확인용
  - `TransactionFailedEvent` — 결제 실패, 재시도는 신규 Transaction
- **트랜잭션 경계**: 기본은 단일 컨텍스트 내 DB 트랜잭션. 컨텍스트 간은 Kafka 이벤트 기반 결과적 일관성. dual-write 위험 인지 → Q3-A 결정 참고.

---

## 핵심 결정 2개

### 결정 1. 숙소 운영 정책 단일 VO + 환불 비율 산출만 숙소 소유, 환불 금액 계산은 예약
- 기존 `PreemptionPolicy`를 `AccommodationOperationPolicy` 로 리네이밍하면서 **선점 TTL + 취소 페널티 정책**을 한 VO로 통합. 페널티 정책은 `[{minDaysToCheckIn, refundRatio}, ...]` 리스트를 JSON 컬럼에 JPA `AttributeConverter` 로 직렬화.
- **페널티 비율 산출**(취소 요청 시각 기준 매칭되는 구간의 `refundRatio` 반환)은 숙소 컨텍스트의 책임.
- **실제 환불 금액 계산**(`paidAmount × refundRatio`)은 예약 컨텍스트의 책임.
- **이유**: 페널티 정책 데이터 소유는 숙소(호스트 설정)가 자연스럽고, 결제 금액과 곱해 최종 환불 금액을 산출하는 행위는 결제·예약 흐름의 일부이므로 예약이 수행. 두 책임이 명확히 분리됨.

### 결정 2. "부분 취소" = 전체 취소 + 페널티 차감 환불, 도메인 이벤트는 `TransactionFullyRefundedEvent` 단일
- 숙박 도메인은 **날짜 단위 부분 취소 불허**. 사용자는 전체 예약 취소만 가능.
- 단, 취소 시점에 따라 페널티가 적용되어 환불 금액이 paidAmount보다 작을 수 있음. 이 케이스를 용어상 "부분 취소"라 부른다.
- 결제 컨텍스트의 `Transaction.cancelWithPenalty` 는 **한 번의 환불 row 만 추가하고 즉시 `FULLY_CANCELLED` 로 전이**. 페널티 잔액은 호스트 몫으로 남고 추가 환불 발생하지 않음.
- 페널티 정책 적용 기준은 **취소 요청 시각** (예약 시점 스냅샷 X) — 일원화 단순함을 위해 트레이드오프 수용.
- **이유**: 도메인 이벤트가 하나로 통일되어 컨슈머 분기가 단순해지고, TransactionDetail append-only 원칙을 유지하면서도 1회 환불 모델이라 잔여 금액 계산 복잡도가 사라짐.

---

## 버린 대안

### A. 날짜 단위 부분 취소 (LineItem 분할/축소)
- **버린 이유**: 비즈니스 정책상 숙박 단위 부분 취소 자체를 허용하지 않음. 또한 단일 `DateRange` 모델을 비연속 날짜 집합으로 확장해야 해서 도메인 복잡도가 폭증.
- **트레이드오프**: 사용자가 일부 일정만 원하는 경우는 "전체 취소 후 재예약" 흐름으로 유도. 두 Transaction 이 독립적으로 발생함.

### B. 페널티 정책의 예약 시점 스냅샷
- **버린 이유**: 같은 호스트 정책에서 예약별로 다른 결과가 나와 일원화가 깨짐. 정책 변경 추적·복원 비용이 호스트 정책 자유도와 비례해 증가.
- **트레이드오프**: 호스트가 정책을 사후 강화해 진행 예약 환불을 줄이는 어뷰즈 가능성. 시스템적으로 막지 않고 운영 분쟁 처리로 풀이 (Q9 결정).

### C. PartialRefundProcessedEvent 누적 모델
- **버린 이유**: "부분 취소" 정의를 1회 환불로 통일했으므로 누적 환불 row가 필요 없음. 이벤트 종류 단일화로 컨슈머 책임 단순화.

### D. 결제 완료 후 호스트 강제 취소를 시스템 자동 환불 처리
- **버린 이유**: 결제 완료된 손님의 예약이 사전 공유 없이 시스템 자동 취소되면 분쟁/CS 비용이 큼. 호스트가 명시적으로 취소 의사를 밝히는 운영 프로세스가 안전.
- **트레이드오프**: 자동화의 즉시성 < 분쟁 방어. 호스트 발 강제 취소는 별도 경로로 100% 환불 지원 예정.

### E. Transactional Outbox 패턴
- **버린 이유**: 학습 프로젝트 범위에서 "DB 서비스 / Kafka 서비스 / 오케스트레이션 메서드 분리" 만으로 commit 후 publish 보장이 가능. 별도 outbox 테이블·워커는 운영 부담만 증가.
- **트레이드오프**: Kafka publish 실패 시 이벤트 유실 가능. 운영 모니터링/재처리에 의존.

---

## 시나리오 결과
- **정상 시나리오** (6/7건 통과 — `step2_validation/scenario.md`):
  - 선점 → 결제 완료 → 예약 확정
  - 선점 TTL 만료 → 예약 만료
  - 만료 후 결제 완료 도착 → 결제 자동 취소
  - 결제 실패 → 재시도 (만료 전까지 재시도 가능)
  - 결제 완료 후 체크인 → 체크아웃
  - 결제 완료 후 고객 취소 → 페널티 차감 환불 ← **Week3 추가/수정 시나리오**
- **예외/경계 시나리오**:
  - 동시 선점 충돌 → 한쪽 실패
  - 체크인 후 취소 시도 → 거부
  - 호스트 강제 차단(시설 문제) → 운영 환불 (시스템 외)
  - 호스트 정책 변경 후 진행 예약 취소 → 변경된 정책 적용 (수용된 트레이드오프)

---

## 테스트 결과
- **정상 케이스**: `TransactionTest` 7건 (PAID 전이, FAILED, 시스템 cancel, cancelWithPenalty 정상/페널티 0/PAID 외 상태 거부 포함). `BookingOrderTest` 9건 (모든 상태 전이 + 거부 케이스). `RoomTest` 3건 (가용성/총액).
- **예외/경계/위험 중 부족한 영역**:
  - **위험**: dual-write commit 실패/Kafka 발행 실패 동시 케이스 (Q3-A 결정 후속 작업으로 분리)
  - **경계**: Redis 장애 시 DB fallback 동시 선점 충돌 (Q5 후속, 운영 구체화 필요)
  - **위험**: 컨슈머 rebalance 시 동일 이벤트 2회 처리 (Q6 status self-check 로 1차 방어)

---

## AI 질문으로 수정된 내용
- **질문**: Q1a "본인 답('예약이 계산')과 코드(`refundAmount` 까지 숙소 반환)가 다른데 어느 쪽이 맞나?"
  - **수정**: `CalculateCancellationRefundUseCase.RefundCalculation` 에서 `refundAmount`/`paidAmount` 제거하고 `appliedRefundRatio`/`daysUntilCheckIn` 만 반환하도록 변경 예정. 곱셈 책임을 예약 컨텍스트의 `BookingOrderService.computeRefundAmount` 로 이전.
- **질문**: Q2a "체크인 처리 누락 시 status가 CONFIRMED로 남아 cancel이 통과한다"
  - **수정**: 숙소별 체크인 시간 필드 + 자동 체크인 처리 배치 도입 결정. 시스템적 불변조건 보장.
- **질문**: Q3-A "DB commit 후 Kafka publish 가 자연 보장되도록 어떻게 설계할 것인가?"
  - **수정**: TransactionService 를 DB 처리 전용·Kafka 발행 전용 두 서비스로 분리하고 오케스트레이터 메서드(non-transactional) 추가 결정.

---

## 고민 포인트
- 호스트가 정책 강화로 손님에게 취소 압박을 주는 어뷰즈 — 시스템적 방어 vs 운영 정책으로 풀기. 후자 선택했으나 모니터링/리포트 도구 필요.
- Kafka 컨슈머 멱등성을 status 기반 self-check 로 통일했으나, 진짜 exactly-once 가 필요한 시점이 오면 별도 처리 ID 테이블 도입을 검토.
- 자동 체크인 배치의 실패 케이스(배치 다운/지연)는 다시 운영 모니터링 영역 — 자동화로 모든 운영 책임을 흡수할 수는 없음.

---

## 체크리스트
- [x] 요구사항~질문 루프 문서 링크 첨부.
- [x] 테스트 유형별 상태 기록.
- [x] 미완료 항목은 TODO/후속 작업 표 정리 (`question_log.md` 의 코드 갭 표).

---

# Week3 추가 — 날짜 단위 부분취소 (정책 반전)

## 요구사항
- **링크/파일**:
  - `step1_requirements/requirement_card.md` — Week3 신규 요구사항 섹션
  - `step1_requirements/ddd_analysis.md` — Week3 신규 분석 섹션
  - `step2_validation/scenario.md` — R1~R9 시나리오
  - `step2_validation/test.md` — Week3 신규 테스트 14건
  - `step3_integration/question_log.md` — Week3 부분취소 질문 6라운드
- **요약**: Week2까지 결정한 "부분취소 = 전체취소 + 페널티 차감 환불"을 정책 반전. 사용자가 첫날 또는 마지막날을 포함한 연속 구간만 부분취소할 수 있도록 도메인을 확장. 활성/취소 날짜 리스트 + 가격 스냅샷을 라인 아이템에 보유, 결제 동기 + 숙소 비동기 + DLQ + 멱등성 키 체계로 일관성 보장.

## 핵심 결정 2개

### 결정 1. `BookingOrderLineItem` = 활성/취소 날짜 리스트의 진실의 원천, `BookingOrder.partiallyCancel(itemId, range)` 가 단일 진입점
- 라인 아이템에 세 가지 데이터를 보유: `activeDateRanges`, `cancelledDateRanges`, `dailyPriceSnapshots` (모두 JPA AttributeConverter 로 JSON 컬럼 매핑, 기존 `CancellationPenaltyTiersConverter` 패턴 재사용).
- `DateRange` 는 활성 구간의 [first, last+1) 로 갱신 — 활성 ↔ DateRange 일관성을 도메인 메서드 안에서만 변경.
- `BookingOrder.partiallyCancel` 안에서: (a) 라인 아이템 검증 (b) 호스트 정책 검증 (c) 첫날/마지막날 포함 연속성 검증 (d) D-N 검증 (e) 활성/취소 리스트 + DateRange 갱신 (f) 활성 0박이면 `cancel()` 위임 (g) 활성 == 요청이면 전체취소 흐름으로 위임. 모든 검증을 한 메서드 안에서 원자적으로 실행.
- **이유**: 데이터·규칙·전이를 분산하면 일관성 보장 비용이 폭증. 단일 메서드 진입점이 불변식 보호 비용을 가장 낮춤.

### 결정 2. 결제 동기 + 숙소 비동기 + 멱등성 키 = `hash(예약ID + 부분취소 날짜)` 단일 흐름
- 부분취소 흐름: lineItem 갱신 + 결제 환불(`refundPartial`) 을 같은 트랜잭션에서 수행 → commit 후 `BookingPartiallyCancelledEvent` 발행 → 숙소 컨슈머가 점유 해제.
- 같은 요청키는 결제 (`request_key` 컬럼 unique) 와 이벤트 컨슈머 양쪽에서 1회만 처리. 동일 요청 재시도 시 같은 결과 반환.
- 결제·이벤트 실패는 DLQ 적재 후 운영 재처리 (Q3-A 의 "DB 서비스 / Kafka 서비스 / 오케스트레이터" 패턴 재사용).
- **이유**: 결제 일관성은 즉시 보장이 필요(돈 문제), 숙소 점유 해제는 결과적 일관성으로 충분. 멱등성 키를 도메인 안에서 결정해 outbox 없이도 중복 방어 가능.

## 버린 대안

### A. 부분취소 정보를 별도 엔티티/테이블로 분리
- **버린 이유**: 통계/집계 요구사항이 현재 없음. 라인 아이템과 함께 로딩되는 편이 도메인 메서드 단순. JSON 컬럼 + AttributeConverter 로 충분.
- **트레이드오프**: 추후 운영 분석 시 별도 집계 테이블/뷰를 추가하는 방식으로 대응.

### B. 가운데 구간 부분취소 허용
- **버린 이유**: 한 예약에 체크인/체크아웃이 두 번 발생하는 비즈니스 도메인 모순. 사용자가 가운데 구간만 빼고 싶다면 "전체 취소 후 양 끝 두 건 재예약" 흐름.

### C. 첫날 포함 부분취소 시 원본 체크인 보존
- **버린 이유**: 새 첫날부터 묵는데 D-N 검사가 원본 5/10 기준이면 사용자 직관 위배. 새 첫날을 새 원본으로 보는 편이 자연스러움.
- **트레이드오프**: "원래 며칠짜리"는 활성+취소 리스트 합으로 복원 가능.

### D. 예약 시점 정책 스냅샷
- **버린 이유**: 호스트 정책 일원화. 동일 호스트 정책이 예약별로 다르게 동작하면 운영 복잡도 폭증.
- **트레이드오프**: 호스트가 정책 강화하는 어뷰즈 가능성. 운영 분쟁/호스트 신뢰도 시스템으로 흡수.

### E. Outbox 패턴으로 결제 멱등성 처리
- **버린 이유**: 요청키 = `hash(예약ID + 날짜)` 만으로 도메인 안에서 멱등성 보장 가능. Outbox 테이블/워커는 운영 부담만 증가.

## 시나리오 결과
- **정상 (3건)**: R1 마지막날 포함, R2 첫날 포함 + 체크인 갱신, 부분취소 미리보기
- **예외 (3건)**: R3 가운데 구간 거절, R8 호스트 정책 = 불가, R9 체크인 후 거절
- **경계 (3건)**: R4 D-N 경계 (5/3 23:59 vs 5/4 00:00), 활성 전체 → 전체취소 변환, 첫날 포함 후 D-N 새 기준 적용
- **위험 (4건)**: R5 누적 페널티, R6 정책 변경 후 요청, R7 DLQ 재처리 사이 중복, BE 비연속 검증

## 테스트 결과
- **총 14건 케이스 (정상/예외/경계/위험 모두 포함)** — `step2_validation/test.md` Week3 신규 섹션 참조.
- **부족한 영역**:
  - **위험**: 결제 환불 성공 + 라인 아이템 갱신 commit 실패 동시 케이스 (Q3-A 결정 패턴 재사용 검증 필요).
  - **위험**: 숙소 점유 해제 컨슈머의 정확히 같은 시점에 새 예약 인입 (timing race) — 운영 모니터링.

## AI 질문으로 수정된 내용
- **PQ7**: "마지막날 포함만"의 비즈니스 정당화가 부족. 가운데 구간이라도 양 끝 둘 중 하나 포함이라면 단일 체크인/체크아웃 유지 가능 → **첫날 또는 마지막날 포함 연속**으로 일반화.
- **PQ8**: 첫날 포함 시 새 체크인 갱신 여부가 미정의 → 새 첫날 = 새 원본 체크인으로 결정.
- **PQ10**: 낙관적 락만으로는 결제 멱등성 부족 → 요청키 도입.
- **PQ4**: 모든 날짜 부분취소 결과의 페널티가 미정의 → 시스템이 전체취소로 자동 변환.

## 파괴적 요구사항 (Week3)
- **시나리오**: "사용자가 첫날 포함 부분취소를 반복적으로 사용해 사실상 예약을 뒤로 미루는 어뷰즈 — 4/29에 5/10~5/11 부분취소 → 새 체크인 5/12 → D-7 정책에 따라 5/5에 5/12~5/13 부분취소 → 5/14부터..."
- **분석**: 매번 페널티가 부과되므로 사용자에게 손해. 호스트 입장에서는 빈 날짜에 다른 손님 받을 기회 발생. 시스템적으로 막을 필요 없음.
- **결정**: 어뷰즈가 아닌 합법적 이용 패턴으로 인정. 누적 페널티가 사용자에게 자연스러운 disincentive.

## 고민 포인트
- 부분취소 + 전체취소 변환의 누적 페널티가 단일 전체취소 페널티보다 클 수 있다 — 사용자에게 미리보기 단계에서 명시 필요.
- DLQ 재처리 사이 결제는 환불됐지만 숙소 점유는 살아 있는 시간이 존재. 다른 고객이 그 시간에 같은 날짜를 시도하면 일시 거절됨 — 운영 가이드.
- 호스트 정책 변경이 진행 중 예약에 즉시 적용 — 약관 충돌 가능. 비즈니스/법무 검토 필요.

## 체크리스트
- [x] Week3 신규 요구사항 카드 반영
- [x] 결정 카드 15개 (질문 로그) → 핵심 결정 2개 + 버린 대안 5개로 정리
- [x] 시나리오 R1~R9 + 테스트 14건 작성
- [x] 코드 갭 표 (`question_log.md` Week3 신규 섹션)
