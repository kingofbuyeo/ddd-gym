[STEP 0: 주차별 진행 로그]

# Weekly Progress Log
START 챗봇과 대화를 끝낼 때마다 이 파일을 갱신해 다음 세션 재진입 포인트를 남깁니다.

## 사용 방법
1. START 챗봇이 주차를 묻기 전에 전체 체크리스트로 미완료 주차를 확인합니다.
2. 주차 섹션은 다음 세부 항목을 요약하도록 되어 있습니다.
   - **Week1**: 요구사항 카드, 용어/컨텍스트, 열린 질문, PR 제출.
   - **Week2**: 애그리게잇/이벤트 해석, 시나리오, 테스트, PR 제출.
   - **Week3**: 질문 루프 통합, 트레이드오프, 최종 PR 제출.
3. 각 항목을 채운 뒤 체크박스를 표시하고, PR/노션/파일 링크를 기록해 다음 대화에서 바로 이어갈 수 있게 합니다.

## 전체 체크리스트
- [x] Week1 기록 완료
- [x] Week2 기록 완료
- [x] Week3 기록 완료

---

### Step 1 – Week1
- **참가자**: yongchul
- **진행 날짜**: 2026-04-15
- **진행 내용 요약**:
  - DDD 핵심 개념 복습 (Bounded Context, Aggregate, Domain Event, 정책 vs 불변조건)
  - 숙박 예약 도메인의 핵심 비즈니스 문제 분석 (더블 부킹 방지)
  - 질문 루프를 통해 도메인 경계 도출:
    - 예약 컨텍스트: 예약자 정보 및 예약 원장 관리
    - 숙소 컨텍스트: 숙소 정보, 일정 관리, Redis 충돌 방지 단일 관리
    - 결제 컨텍스트: 결제 처리 및 Kafka 이벤트 발행
  - 선점(Preemption) 설계 결정: "예약하기" 클릭 시점에 숙소 도메인이 Redis 키 생성
  - TTL 정책: 기본 1시간, 숙소/이벤트별 조절 가능한 정책으로 분리
  - 결제 완료/실패는 Kafka 이벤트로 숙소 도메인에 비동기 전달

- **핵심 설계 결정**:
  1. 숙소 도메인이 Redis 충돌 방지 계층을 단일 관리 (모든 채널이 숙소 도메인을 통해 선점 확인)
  2. 선점 상태는 도메인 불변조건이 아닌 Redis TTL 정책으로 처리

- **이월된 열린 질문**:
  1. TTL 만료 직후 결제 완료 이벤트가 도착하면 숙소 도메인은 어떻게 처리하는가?
  2. Redis 장애 시 Fallback 전략은 무엇인가?
  3. Kafka 이벤트 중복 수신 시 멱등성 보장 방법은?
  4. 호스트가 선점 중인 일정을 강제 차단할 경우 고객 보상 처리 방법은?

- **산출물**:
  - `step1_requirements/requirement_card.md` 완성
  - `step1_requirements/ddd_analysis.md` 초안 완성

- **AI 대화 로그 링크/메모**: Claude Code (claude-sonnet-4-6) 세션, 2026-04-15

- **PR/노션 링크**: -

- **다음 액션**:
  - Week2: 시나리오 작성 (Given/When/Then)
  - Week2: 정상/예외/경계/위험 테스트 케이스 설계
  - Week2: ddd_analysis.md Aggregate 책임 상세화

---

### Step 2 – Week2
- **참가자**: yongchul
- **진행 날짜**: 2026-04-21
- **진행 내용 요약**:
  - TTL 만료 후 결제 완료 시나리오 심층 분석 (질문 루프 5회 이상)
  - Booking 상태 머신에 `EXPIRED` 추가 (요청됨 → 만료됨: 최종 상태)
  - Kafka 파티션 키 설계 결정: BookingID를 파티션 키로 사용하여 `SchedulePreemptionExpired`와 `TransactionCompleted` 순서 보장
  - Redis Value에 BookingID 포함 설계 (TTL 만료 이벤트 발행 시 BookingID 추출용)
  - `SchedulePreemptionExpired` 수신 주체 변경: 없음 → 예약 컨텍스트
  - `TransactionCancelled` 이벤트 신규 도출 (Booking EXPIRED 확인 후 결제 컨텍스트 발행)
  - Given/When/Then 시나리오 7개 작성 (정상 2, 예외 3, 경계 1, 위험 1)
  - 테스트 케이스 10개 작성 (정상 3, 예외 3, 경계 2, 위험 2)
  - 코틀린 코드 반영: BookingStatus.EXPIRED, BookingOrder.expire(), 도메인 이벤트 클래스 신규 생성

- **핵심 설계 결정**:
  1. Booking 상태 `EXPIRED` 도입: TTL 만료 후 결제 완료된 예약의 최종 상태
  2. Kafka 파티션 키 = BookingID: 동일 예약 관련 이벤트의 순서 보장
  3. Redis Value = BookingID: TTL 만료 시 숙소 컨텍스트가 어느 예약의 선점인지 식별
  4. `DomainEvent` 인터페이스에 `kafkaPartitionKey` 명시: 이벤트 발행 계층에서 파티션 키 일관성 강제

- **이월된 열린 질문**:
  1. Redis 장애 시 Fallback 전략은 무엇인가? 예약 기능 전체 차단 vs DB Fallback
  2. Kafka 이벤트 중복 수신 시 `BookingConfirmed` 멱등성을 어떻게 보장하는가?
  3. 호스트가 이미 선점 중인 일정을 강제 차단할 경우 선점 고객 보상 처리 방법은?
  4. 외부 OTA 채널의 예약이 숙소 도메인을 거치지 않고 직접 인입되는 경우의 처리 방식은?

- **산출물**:
  - `step2_validation/scenario.md` 완성 (7개 시나리오)
  - `step2_validation/test.md` 완성 (10개 테스트 케이스)
  - `step1_requirements/ddd_analysis.md` 업데이트 (도메인 이벤트 Kafka 파티션 키, Booking 상태 흐름, ScheduleKey Value 설계 반영)
  - 코틀린 코드: `BookingStatus`, `BookingOrder`, 도메인 이벤트 클래스 3종, 테스트 3건 추가

- **AI 대화 로그 링크/메모**: Claude Code (claude-sonnet-4-6) 세션, 2026-04-21

- **PR/노션 링크**: -

- **다음 액션**:
  - Week3: 질문 루프 5개 통합 (`step3_integration/question_log.md`)
  - Week3: 핵심 결정 2개 도출 (`step3_integration/summary_outline.md`)
  - Week3: 파괴적 요구사항 제안

---

### Step 3 – Week3
- **참가자**: yongchul
- **진행 내용 요약**:
  - DDD Gym 5개 영역(경계·책임·트랜잭션·이벤트·상태) 질문 루프 1라운드 완료.
  - 답변에서 드러난 약점에 대해 보강 질문 2라운드 진행 (Q1a, Q1b, Q2a, Q3-A).
  - Week2 이월 4개 질문(Redis fallback, Kafka 멱등성, 호스트 강제 차단 보상, OTA 직접 인입) 통합 답변 정리.
  - 파괴적 요구사항 1건(호스트 정책 강화 어뷰즈) 제안 및 결정 도출.
- **확정된 핵심 결정 2개**:
  1. 숙소 운영 정책 단일 VO (`AccommodationOperationPolicy` = 선점 TTL + 페널티). 페널티 비율 산출은 숙소가, 환불 금액 계산(`paidAmount × ratio`)은 예약이 책임.
  2. "부분 취소" = 전체 취소 + 페널티 차감 환불. 도메인 이벤트는 `TransactionFullyRefundedEvent` 단일. 페널티 정책 적용 기준은 취소 시점.
- **버린 대안**: 날짜 단위 부분 취소 / 예약 시점 정책 스냅샷 / `PartialRefundProcessedEvent` 누적 / 호스트 강제 취소 자동 환불 / Outbox 패턴.
- **도출된 코드 갭** (후속 작업, `question_log.md` 표 참조):
  - Q1a: `RefundCalculation` 에서 `refundAmount`/`paidAmount` 제거, 곱셈 책임을 예약 컨텍스트로 이전
  - Q2a: 숙소별 체크인 시간 + 자동 체크인 배치 도입
  - Q3-A: DB 서비스 / Kafka 서비스 / 오케스트레이션 메서드 분리 (오케스트레이션 non-transactional)
  - Q7/Q9: 호스트 발 강제 취소 경로(100% 환불) 별도 API 추가
  - Q5: Redis 장애 DB fallback 동시 선점 race 방어 구체화
- **AI 대화 로그 링크/메모**: Claude Code (claude-opus-4-7) 세션, 2026-04-27. CLAUDE.md "정답 금지, 질문만" 코치 모드로 진행.
- **PR/노션 링크**: -
- **코드 갭 적용 결과 (B방식 — 5건 전부 적용 완료)**:
  - **Q1a**: `CalculateCancellationRefundUseCase.calculateRefundRatio` 로 변경, 환불 금액 계산 책임을 `BookingOrderService.computeRefundAmount` 로 이전 (paidAmount × ratio).
  - **Q3-A**: `TransactionDataService` (DB·`@Transactional`) + `TransactionService` (오케스트레이터, **`@Transactional` 미부착**) 분리. DB commit 후 Kafka publish 자연 보장.
  - **Q7/Q9**: `HostCancelOrderUseCase` 신설, `POST /api/v1/host/booking-orders/{id}/cancel` 엔드포인트, FE 예약 상세에 호스트 강제 취소 카드 추가 (페널티 미부과 100% 환불).
  - **Q2a**: `Accommodation.checkInTime` 필드 추가 + `AutoCheckInScheduler` (`@EnableScheduling`, 5분 주기) 구현. RegisterAccommodationPage 에 체크인 시간 입력 추가.
  - **Q5**: `PreemptionFallback` 엔티티 + 레포 추가, `SchedulePreemptionRedisAdapter` 가 `RedisConnectionFailureException` 캐치 시 DB 폴백 INSERT (unique 제약으로 race 방어).
- **검증 상태**: BE `./gradlew test` BUILD SUCCESSFUL, FE `tsc --noEmit` 통과.
- **다음 액션**:
  - 통합 테스트 보강 (BE: hostCancel / DB-fallback / 자동 체크인 단위 테스트, FE: 호스트 강제 취소 UX)
  - 운영 모니터링 항목 정리 (자동 체크인 실패 알림, Redis 장애 감지, 폴백 row 누적 추이)
  - PR 본문에 `summary_outline.md` 인용 + 13개 Q&A 링크 첨부
