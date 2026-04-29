[STEP 3: 질문 루프 — 통합 Q&A]

# Week3 질문 루프 통합 기록

DDD Gym 5개 영역(경계·책임·트랜잭션·이벤트·상태) 질문 루프 + 이월 4개 질문 + 파괴적 요구사항 1개에 대한 코치 질문과 답변을 정리한 기록.
"정답 금지, 질문만"의 코치 모드로 진행되었으며, 답변에서 드러난 약점은 보강 질문(2라운드)으로 다시 검증함.

---

## 1라운드 — 5개 영역 약점 질문

### Q1. 경계 — 페널티 계산 책임은 정말 숙소 컨텍스트에 있어야 하나?
- **질문 의도**: 페널티 계산에는 결제(paidAmount)와 예약(checkInDate) 데이터가 모두 필요하다. 정책 데이터만 숙소에 있고 계산은 누가 해도 된다면 "숙소 소유"라 부를 자격이 있는가?
- **답변 (yongchul)**: 페널티 정책은 숙소 컨텍스트가 소유한다. 예약 컨텍스트가 체크인일을 전달하면 숙소가 잔여 일수를 확인해 매칭되는 페널티 정보를 반환하고, 예약 컨텍스트가 그 정보를 바탕으로 실제 환불 금액을 계산한다.
- **드러난 약점**: 답변과 현 코드가 다름. `CalculateCancellationRefundUseCase` (`accommodation/application/port/in/CalculateCancellationRefundUseCase.kt:13-26`) 는 paidAmount까지 input 으로 받고 refundAmount까지 output 으로 반환하는 구조 → 보강 질문 Q1a 로 이어짐.

### Q2. 책임 — `BookingOrder` Aggregate가 보호하는 불변조건은 무엇인가?
- **질문 의도**: BookingOrder는 status/expiresAt/guestInfo만 가지고 DateRange/Room 정보는 LineItem에 분리되어 있다. "체크인 직전까지 취소 가능" 같은 규칙은 어떤 데이터로 검증되는가?
- **답변 (yongchul)**: BookingOrder의 status가 불변조건을 보호한다. 시스템에서 발생하는 이벤트들에 따라 BookingOrder의 상태가 변경되고, 변경된 상태에 따라 BookingOrder의 불변상태가 유지된다.
- **드러난 약점**: status는 보호 *대상*이며 보호 *수단*은 도메인 메서드와 트랜잭션 원자성. status를 CHECKED_IN으로 전이시키는 외부 액션이 누락되면 "체크인 후 취소 불가" 규칙이 우회 가능 → 보강 질문 Q2a 로 이어짐.

### Q3. 트랜잭션 — `confirmOrder`의 원자성 경계는 어디까지인가?
- **질문 의도**: confirmOrder 한 메서드 안에서 (a) Transaction 생성/완료, (b) Kafka publish, (c) order.confirm(), (d) Redis 선점 확정, (e) ConfirmedBookingDate INSERT 5가지가 일어난다. DB 트랜잭션은 (a)(c)(e)만 보호하고 (b)(d)는 외부 시스템 — (e) 실패 롤백 시 (b)(d)는?
- **답변 (yongchul)**: 흐름은 모든 DB 처리 후 → Kafka 발행 → Redis 작업 순서로 진행되므로 문제없음.
- **드러난 약점**: 답변은 "코드 라인 순서"를 의미하는 듯하나, 현재 `TransactionService.complete()` (`transaction/application/service/TransactionService.kt:36-48`) 는 `@Transactional` 메서드 안에서 save() 와 publish() 를 순차 호출 → publish는 **commit 이전**에 발생. 즉 dual-write 문제 미방어 → 보강 질문 Q3-A 로 이어짐.

### Q4. 이벤트 — `TransactionFullyRefundedEvent` 1건이 두 컨텍스트에서 처리될 때 순서 보장이 가능한가?
- **질문 의도**: 같은 이벤트를 예약 측 consumer 와 숙소 측 consumer 가 다른 컨슈머 그룹으로 병렬 처리하면 ConfirmedBookingDate 삭제 책임자가 모호해진다. 누가 공식 책임자인가?
- **답변 (yongchul)**: 예약 일정 관리는 예약 컨텍스트가 책임진다. 숙소 컨텍스트는 해당 이벤트를 사용하지 않아도 무방. 예약 컨텍스트에서 취소된 예약 날짜들을 모두 제거하면, 해당 일자는 예약 가능한 상태로 노출된다.
- **드러난 약점**: 코드 점검 결과 답변과 일치 — `BookingTransactionEventConsumer` (`booking/adapter/in/kafka/BookingTransactionEventConsumer.kt:33-56`) 만 `TransactionFullyRefundedEvent` 를 수신하며, 숙소 측 `AccommodationTransactionEventConsumer` 는 해당 이벤트 핸들러를 갖지 않음. ConfirmedBookingDate 삭제는 예약 측이 `schedulePreemptionUseCase.releaseConfirmed()` (숙소 컨텍스트의 in-port) 를 호출하는 형태 → 호출은 예약, 데이터 소유는 숙소. 책임이 명확함.

### Q5. 상태 — EXPIRED Booking에 결제가 늦게 도착하는 경우의 상태 전이는 안전한가?
- **질문 의도**: Booking1 EXPIRED 처리 → Booking2가 같은 일정 CONFIRMED → Booking1의 Transaction이 늦게 도착해 cancel 처리될 때, Booking2의 ConfirmedBookingDate를 건드리지 않는가?
- **답변 (yongchul)**: 카프카 이벤트 키가 예약 아이디(BookingId)이므로 만료/결제 이벤트의 순서 보장은 예약 단위로 이루어진다. 숙소의 특정 방·일자 기준 체크가 아니므로 시나리오는 발생하지 않는다.
- **추가 검증**: ConfirmedBookingDate 삭제는 `confirmedBookingDateJpaRepository.deleteByBookingOrderId(...)` (`SchedulePreemptionService.releaseConfirmed`) 로 BookingId 기준이라 안전. 또한 EXPIRED는 결제 이전 상태라 ConfirmedBookingDate 자체가 생성되지 않은 상태에서 만료되므로 충돌 자체가 없음.

---

## 2라운드 — 보강 질문

### Q1a. (Q1 보강) 답변과 코드가 어긋남 — 어느 쪽이 본 의도?
- **질문**: 코드는 환불 금액까지 숙소가 계산하는 구조. 본인 답("예약이 계산")이 의도라면 `RefundCalculation`에서 `refundAmount`를 빼고 `appliedRefundRatio`만 반환해야 함. 그 비율을 paidAmount와 곱하는 책임은 누가?
- **답변 (yongchul)**: 환불 금액 계산 책임은 예약 컨텍스트가 가진다. 코드를 답변 의도에 맞게 수정한다.
- **결정 → 코드 갭**: `CalculateCancellationRefundUseCase.RefundCalculation`에서 `refundAmount`/`paidAmount` 필드 제거, `appliedRefundRatio`/`daysUntilCheckIn`만 반환. `BookingOrderService.computeRefundAmount` 가 ratio × paidAmount 계산을 직접 수행하도록 변경 필요.

### Q1b. (Q1 보강) 정책 스냅샷 vs 취소 시점 조회
- **질문**: 호스트가 정책을 수정하는 시점에 진행 중인 예약(결제 완료, 미취소)이 있을 때, 적용 기준은 예약 시점인가 취소 시점인가?
- **답변 (yongchul)**: 취소 시점의 패널티 정보를 조회해 적용한다. 예약별 스냅샷을 두면 동일 호스트 정책에서 예약별로 다르게 동작해 일원화가 깨지므로 단순함을 위해 취소 시점 정책으로 정한다.
- **트레이드오프 인지**: 호스트가 정책 강화로 진행 예약 환불을 줄이는 어뷰즈 가능성 → 파괴적 요구사항 Q9 로 이어짐.

### Q2a. (Q2 보강) status 전이 누락 시 "체크인 후 취소 불가" 우회
- **질문**: 호스트가 체크인 처리를 누락하면 status가 CONFIRMED로 남아 cancel이 통과한다. 운영 문제인가, 시스템 책임인가?
- **답변 (yongchul)**: 숙소별 체크인 시간을 관리하고, 체크인 날짜이면서 체크인 시간이 지난 예매건에 대해 시스템이 자동으로 체크인 처리를 수행해 시스템적으로 불변을 보장한다.
- **결정 → 코드 갭**: 자동 체크인 처리 배치/스케줄러 구현 필요. 숙소에 `checkInTime` 필드 추가, 주기적 잡으로 `CheckInUseCase.checkIn` 호출.

### Q3-A. (Q3 보강) Dual-Write 방어 메커니즘 — 어느 패턴?
- **질문**: AFTER_COMMIT vs Outbox 패턴 중 어느 쪽?
- **답변 (yongchul)**: 별도 패턴은 사용하지 않는다. **DB 처리만 담당하는 `@Transactional` 서비스**와 **Kafka 발행만 담당하는 서비스**를 분리하고, 둘을 호출하는 **오케스트레이션 메서드**를 별도로 둔다. 오케스트레이션은 DB 서비스 호출 종료(= commit 완료) 후 Kafka 서비스를 호출하므로 commit 후 발행이 자연 보장된다.
- **⚠️ 중요한 운영 노트**: 오케스트레이션 메서드에 **`@Transactional`을 절대 붙이지 말 것**. 붙이면 자식 호출이 inner-tx로 합쳐져 commit이 오케스트레이션 종료 시점이 되고 같은 dual-write 문제가 재발한다. 또한 Spring AOP 특성상 self-invocation에는 `@Transactional`이 작동하지 않으므로 호출 대상은 반드시 다른 빈이어야 함.
- **트레이드오프**: Outbox 미사용 = 장애 복구 불가능. Kafka publish 실패 시 이벤트 유실 가능. 이 위험은 받아들이고 운영 모니터링/재처리로 해결.

---

## 3라운드 — 이월 질문 (Week2 → Week3)

### Q5. Redis 장애 시 Fallback 전략
- **질문**: Redis 장애 시 예약 기능 전체 차단 vs DB Fallback?
- **답변 (yongchul)**: DB의 데이터를 조회하도록 fallback. 사용자 예약 서비스 제공에는 문제 없음.
- **남은 약점**: Redis가 막아주던 동시 선점 충돌이 DB fallback으로 이전될 때 race condition 방어 메커니즘은? (DB unique constraint? select-then-insert race?) — Week3에서는 결정 보류, 운영 구체화 필요.

### Q6. Kafka 이벤트 중복 수신 시 멱등성
- **질문**: 컨슈머가 같은 이벤트를 두 번 받는 경우(rebalance, crash 후 재시작) 멱등성을 어디까지 책임지나?
- **답변 (yongchul)**: 프로듀서 측 idempotent producer 설정 + 키 설계로 중복 발행을 막고, 컨슈머 측은 status 기반 self-check로 처리한다. 100% 보장은 어렵지만 최대한 중복 처리가 되지 않도록 한다.
- **현 코드 적용**: `BookingTransactionEventConsumer.onTransactionFullyRefunded` 에서 `if booking.status == CANCELLED return` 으로 멱등 처리됨 (`booking/adapter/in/kafka/BookingTransactionEventConsumer.kt:38-41`). `confirmPreemption` 도 이미 확정된 날짜 제외 후 insert 하도록 보강됨 (`accommodation/application/service/SchedulePreemptionService.kt:42-60`).

### Q7. 호스트가 선점/예약 중 일정 강제 차단 시 보상
- **질문**: 시설 문제로 호스트가 강제 차단할 때 선점/결제 고객에 대한 처리는?
- **답변 (yongchul)**:
  - 결제 전 선점 고객: 선점 만료 처리 + PDP 페이지에 공지 노출.
  - 결제 완료 고객: 시스템 자동 처리 X. **운영 프로세스에서 호스트가 직접 명시적으로 취소하고 100% 환불**을 진행 (페널티 부과 X).
- **결정**: 호스트 강제 취소 경로는 **고객 취소 경로와 별도 API/도메인 흐름** 으로 분리. 패널티 정책 적용 대상이 아님.

### Q8. OTA 직접 인입 (자사 도메인 우회)
- **질문**: OTA 채널의 예약이 숙소 도메인을 거치지 않고 직접 인입되는 경우?
- **답변 (yongchul)**: 현재 시점은 미고려 (스코프 외). 추후 고려 시 OTA 전용 API를 제공해 자사 데이터 일관성을 유지하는 형태로 설계.
- **결정**: Week3 범위 외, 의도적 보류.

---

## 4라운드 — 파괴적 요구사항

### Q9. 호스트 정책 강화 어뷰즈 시나리오
- **시나리오**: "호스트가 결제 완료된 예약을 본 후, 페널티 정책의 환불 비율을 모두 50%로 강화하고, 손님에게 '취소해 주세요' 라고 강요한다."
- **본인 결정 (Q1b)과의 충돌**: 취소 시점 정책 일원화는 이 어뷰즈 시나리오를 시스템적으로 막지 않음.
- **답변 (yongchul)**: 호스트에 의해 강제로 취소되는 경우는 **운영 프로세스 또는 호스트 명시적 취소 경로**로 진행되어 **페널티 부과 없이 100% 환불**된다. 손님이 호스트의 사회적 압박으로 자발적 취소를 누르는 형태의 어뷰즈는 시스템이 막을 수 없으므로 운영 분쟁 처리에 위임한다.
- **확정 결정**: Q1b "취소 시점 정책 일원화"는 **유지**. 다만 **호스트 발 취소는 별도 경로(100% 환불)**로 분리하여 호스트가 직접 취소할 동기는 있되, 손님 압박형 어뷰즈는 운영팀이 사후 분쟁으로 처리.

---

## 도출된 코드 갭 (Action Items)

| # | 출처 질문 | 변경 대상 | 변경 내용 |
|---|----------|----------|----------|
| 1 | Q1a | `CalculateCancellationRefundUseCase.kt`, `BookingOrderService.kt` | RefundCalculation 에서 refundAmount/paidAmount 제거, appliedRefundRatio·daysUntilCheckIn 만 반환. 환불 금액 계산은 예약 컨텍스트가 수행 |
| 2 | Q2a | `Accommodation` (체크인 시간 필드), 자동 체크인 잡 | 숙소별 체크인 시간 도입, 주기적 자동 체크인 처리 배치 |
| 3 | Q3-A | `TransactionService.kt`, 신규 `*Orchestrator` | DB 서비스 / Kafka 서비스 / 오케스트레이션 메서드 분리. 오케스트레이션은 plain (`@Transactional` 미부착) |
| 4 | Q7 / Q9 | 신규 `HostCancelOrderUseCase` 또는 별도 endpoint | 호스트 발 강제 취소 경로 — 페널티 미부과, 100% 환불 |
| 5 | Q5 | `SchedulePreemptionPort` Redis adapter | Redis 장애 시 DB fallback 분기 + 동시 선점 race 방어 (운영 구체화 필요) |

---

## 체크리스트

- [x] 5개 영역(경계·책임·트랜잭션·이벤트·상태) 질문 1개씩 도출
- [x] 답변에서 드러난 약점에 보강 질문 1라운드 더 진행
- [x] Week2 이월 4개 질문 통합 답변 정리
- [x] 파괴적 요구사항 1개 제안 + 결정
- [x] 답변 인용 시 출처 코드 라인 포함 (`file_path:line_number`)
- [x] 도출된 코드 갭은 별도 표로 정리, 후속 작업 추적 가능

---

# Week3 추가 — 날짜 단위 부분취소 도입 질문 루프

> 신규 요구사항 "날짜 단위 부분취소 허용"을 도입하기 위해 5개 영역(경계·책임·트랜잭션·이벤트·상태)에 걸쳐 6라운드의 질문/답변을 진행. 결정은 15개 카드로 정리됨.

## 1라운드 — 경계/책임 시작

### PQ1. 경계 — 날짜별 가격 정보는 누구의 책임인가?
- **질문 의도**: 가격은 호스트가 정하는데, 날짜별 가격 List 를 BookingOrderItem 이 들고 있다면 "가격 결정 책임"이 예약으로 넘어오는 것 아닌가?
- **답변**: 예약 시점에 사용자가 선택한 일정의 **가격 스냅샷**이 의미. 가격 결정 책임은 여전히 숙소가 가지되, 환불 계산용 사본을 예약이 보유. AttributeConverter 로 JSON 직렬화.
- **결정**: `BookingOrderLineItem.dailyPriceSnapshots: List<DailyPrice>` 필드 추가. 예약 시점 1박 가격을 박제.

### PQ2. 책임 — "연속된 날짜만 부분취소"는 비즈니스 규칙인가 구현 편의인가?
- **질문 의도**: 호텔에서 4/3, 4/15 비연속 부분취소가 진짜 안 되는가? 호스트 입장에선 다른 손님 받을 기회 아닌가?
- **답변**: 비연속 부분취소는 한 예약에 체크인/체크아웃이 여러 번 발생 → 상태 전이 모순. 비즈니스 도메인 규칙으로 강제.
- **드러난 약점**: "연속"의 정의가 모호 — 끝쪽인가 가운데도 가능한가?

### PQ3. 트랜잭션 — 결제·도메인·이벤트의 원자성 경계
- **질문**: 부분취소의 (a) lineItem 갱신 (b) 결제 환불 (c) 숙소 점유 해제 — 이 셋의 원자성은?
- **답변**: 결제 환불 + lineItem 갱신은 동기 (예약 컨텍스트 트랜잭션), 숙소 점유 해제는 비동기 이벤트 + DLQ.

## 2라운드 — 약점 보강

### PQ4. 상태 — 모든 날짜 부분취소 = 전체취소?
- **질문**: 5박 모두 부분취소로 선택하면 결과는? 부분취소 페널티? 전체취소 페널티?
- **답변**: FE에서 전체 일정 선택 시 전체취소 API 로 보내고, BE에서도 활성 전체 = 요청이면 **전체취소 흐름으로 변환**. 같은 결과를 보장.
- **결정 카드 #1**: 활성 전체 = 요청 범위인 경우 시스템이 전체취소(`cancel()`)로 자동 변환.

### PQ5. 책임 — 환불 금액 계산은 누가?
- **질문**: 페널티 비율은 숙소가 결정, 가격은 예약이 보유. 최종 환불 = 가격 × (1 - 페널티) 는 누가?
- **답변**: Q1a 결정 재사용 — 환불 금액 계산은 예약 컨텍스트가 수행. 숙소는 페널티 비율만 반환.

### PQ6. 경계 — 부분취소 정책은 어디에?
- **질문**: 기존 `AccommodationOperationPolicy` (전체취소 환불 비율)와 신규 부분취소 정책을 통합 vs 분리?
- **답변**: 통합. 단, 내부에 `PartialCancellationPolicy` 서브 객체로 응집도 분리.
- **결정 카드 #2**: `AccommodationOperationPolicy.partialCancellationPolicy: PartialCancellationPolicy?` 추가.

## 3라운드 — 시나리오 검증 (드러난 모순)

### PQ7. 경계 — 마지막날 포함만? 첫날 포함도?
- **시나리오**: 4/1~5/1 예약에서 가운데 4/15~4/20 부분취소 = 체크인/체크아웃 두 번 발생.
- **답변**: 첫날 포함 또는 마지막날 포함 연속만 허용. 가운데 구간 거절.
- **결정 카드 #3**: "첫날 또는 마지막날을 포함한 연속 구간만" 정책.

### PQ8. 상태 — 첫날 포함 부분취소 후 체크인 일자는?
- **질문**: 5/10~5/15 예약 → 5/10~5/12 부분취소. 새 체크인은 5/12? 원본 5/10?
- **답변**: 첫날 포함 시 새 첫날이 **새로운 원본 체크인**으로 갱신. 마지막날 포함 시 원본 유지.
- **결정 카드 #4**: 첫날/마지막날 포함의 비대칭 — 첫날만 원본 갱신.

### PQ9. 정보 모델 — DateRange 와 활성/취소 리스트의 일관성
- **질문**: DateRange + 활성 리스트 + 취소 리스트 세 곳의 일관성을 누가 보장?
- **답변**: `BookingOrder.partiallyCancel(itemId, range)` 단일 도메인 메서드 안에서 세 가지를 원자적 갱신. DateRange 는 활성 구간의 [first, last+1).
- **결정 카드 #5, #6**: `BookingOrder` AR + `partiallyCancel` 단일 진입점, DateRange = 활성 구간.

## 4라운드 — 트랜잭션/이벤트 정밀화

### PQ10. 트랜잭션 — 결제 멱등성은 어떻게 보장?
- **질문**: 낙관적 락은 예약 컨텍스트만 보호. 결제 호출 직전 프로세스 죽음 + 사용자 재시도 시 중복 환불 위험.
- **답변**: 요청키 = `hash(예약ID + 정렬된 부분취소 날짜)`. 결제 호출 시 헤더로 전달, 이벤트 발행 시 key 로 사용. 결제·이벤트 양쪽에서 멱등성 보장.
- **결정 카드 #11**: 동일 요청키 = 1회 처리 보장.

### PQ11. 이벤트 — 부분취소의 정확한 도메인 사실은?
- **질문**: `BookingPartiallyCancelled` 인가 `BookingDatesReleased` 인가?
- **답변**: `BookingPartiallyCancelled` (예약 행위가 도메인 사실).
- **결정 카드 #10**: 부분취소 환불 성공 후 이벤트 발행, 숙소가 비동기 컨슈머로 점유 해제.

## 5라운드 — 정책 시점/마이그레이션/거절 표현

### PQ12. 정책 시점 — 예약 시점 스냅샷 vs 요청 시점 정책?
- **질문**: 호스트가 페널티 정책을 강화한 후 사용자 부분취소 요청. 어느 정책 적용?
- **답변**: **요청 시점 정책 적용**. 변경 위험은 호스트가 부담. 동일 호스트 정책 일원화 우선.
- **결정 카드 #8**: Q1b 결정과 일관 (요청 시점 일원화).

### PQ13. 마이그레이션 — 정책이 NULL 인 숙소는?
- **질문**: 부분취소 정책 컬럼이 추가되기 전 등록된 숙소는?
- **답변**: NULL = 부분취소 불가로 도메인이 해석. 호스트가 명시적으로 활성화 전엔 적용 안 됨.
- **결정 카드 #9**: NULL 정책 = 부분취소 불가, 도메인 규칙으로 표현.

### PQ14. 거절 표현 — 사용자에게 어떻게 노출?
- **질문**: "부분취소 불가" 사유를 도메인이 표현해야 하나, 표현 계층이 표현해야 하나?
- **답변**: 표현 계층의 관심사. 사용자가 사유 없이 거절당하면 CS 인입 폭증 → 명시적 메시지 노출.
- **결정 카드 #14**: 거절 사유는 사용자에게 표시 (호스트 정책 / 기간 외 / 위치 위반 등).

## 6라운드 — 결정 카드 확정

15개 결정 카드:

| # | 결정 |
|---|------|
| 1 | 연속 구간 = 첫날 또는 마지막날 포함만 |
| 2 | 절대 규칙 = 체크인 시작 후 어떤 취소도 불가 |
| 3 | 가능 기간 = 원본 체크인 D-N 시점까지 요청 |
| 4 | 첫날 포함 부분취소 시 새 첫날 = 새 원본 체크인 |
| 5 | 애그리거트 = `BookingOrder` 루트, `partiallyCancel(itemId, range)` |
| 6 | 정보 모델 = 활성 리스트 + 취소 리스트 + 날짜별 가격 스냅샷, DateRange = 활성 범위 |
| 7 | `AccommodationOperationPolicy` 내부에 `PartialCancellationPolicy` 서브 객체 |
| 8 | 정책 적용 = 요청 시점 (변경 위험 = 호스트 부담) |
| 9 | NULL 정책 = 부분취소 불가 (도메인 규칙) |
| 10 | 결제 동기 + 숙소 비동기 이벤트 + DLQ 재처리 |
| 11 | 멱등성 키 = `hash(예약ID + 부분취소 날짜)`, 결제·이벤트 양쪽 사용 |
| 12 | 환불 기록 = 결제 컨텍스트에 환불액·페널티액 분리 저장 |
| 13 | 누적 부분취소 + 전체취소 변환의 합산 페널티는 정책에 따라 다를 수 있음 |
| 14 | 거절 사유는 사용자에게 노출 (호스트 정책 / 기간 외 / 위치 위반) |
| 15 | 활성 전체 부분취소 = 시스템이 전체취소로 변환 |

## 도출된 코드 갭 (Week3 신규 — Action Items)

| # | 결정 카드 | 변경 대상 | 변경 내용 |
|---|----------|----------|----------|
| 1 | #6 | `BookingOrderLineItem` | `activeDateRanges`, `cancelledDateRanges`, `dailyPriceSnapshots` 필드 + `DailyPriceListConverter`, `DateRangeListConverter` |
| 2 | #5 | `BookingOrder` | `partiallyCancel(itemId, range, requestKey)` 도메인 메서드 |
| 3 | #7 | `AccommodationOperationPolicy`, `PartialCancellationPolicy` | 서브 VO + JPA 매핑 |
| 4 | #10, #11 | `RefundTransactionUseCase`, `Transaction` | `refundPartial(refundAmount, penaltyAmount, requestKey)` 추가, 멱등성 키 컬럼 |
| 5 | #10 | `BookingDomainEvent`, 신규 컨슈머 | `BookingPartiallyCancelledEvent` 정의, 숙소 측 컨슈머 추가 |
| 6 | #14 | `BookingOrderController`, FE | 미리보기 + 실행 엔드포인트 분리, 거절 사유 응답 표준화 |
| 7 | #15 | `BookingOrderService` | 활성 전체 = 요청 시 `cancel()` 위임 분기 |
