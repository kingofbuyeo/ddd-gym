[STEP 1: DDD 해석]

# DDD 분석

## 체크리스트
- [x] 컨텍스트/애그리게잇/이벤트 후보가 각각 1개 이상이다.
- [x] 규칙을 정책 vs 불변조건으로 분류했다.
- [x] 트랜잭션 경계를 설명했다.
- [x] 선택한 방식과 버린 대안을 비교했다.
- [x] 트레이드오프를 명시했다.

---

## 1. Bounded Context 후보

### 예약 컨텍스트 (Booking Context)
- **책임**: 누가, 어떤 숙소의 어떤 일정을 예약하는지 관리. 예약자 정보와 예약 원장 데이터 보관.
- **핵심 용어**: 예약(Booking), 예약자(Guest), 예약 상태(BookingStatus)
- **외부 의존**: 숙소 컨텍스트에 일정 선점 요청, 결제 컨텍스트에 결제 요청

### 숙소 컨텍스트 (Accommodation Context)
- **책임**: 호스트의 숙소 정보 관리, 숙소 일정 관리, 일정 선점/충돌 방지(Redis 키) 단일 관리
- **핵심 용어**: 숙소(Accommodation), 숙소 일정(AccommodationSchedule), 선점 정책(PreemptionPolicy)
- **외부 의존**: 없음 (모든 도메인이 숙소 컨텍스트를 통해 일정 충돌 확인)

### 결제 컨텍스트 (Transaction Context)
- **책임**: 결제 금액 계산, 결제 요청/완료/실패 처리, 결제 완료 시 Kafka 이벤트 발행, 부분/전체 취소 및 환불 원장 관리
- **핵심 용어**: 거래(Transaction), 거래 상태(TransactionStatus), 거래 상세(TransactionDetail)
- **외부 의존**: 결제 완료/실패 시 숙소 컨텍스트에 선점 해제 또는 확정 요청

```
[ 예약 컨텍스트 ] ──선점 요청──▶ [ 숙소 컨텍스트 ]
       │                                  ▲
       └──결제 요청──▶ [ 결제 컨텍스트 ] ──Kafka 이벤트(확정/실패)──┘
```

---

## 2. Aggregate 후보

### Booking (예약 컨텍스트)
- **Aggregate Root**: Booking
- **포함 객체**: GuestInfo, DateRange, BookingStatus
- **책임**: 예약 상태 전이 관리, 체크인/체크아웃 불변조건 보호
- **불변조건**: 취소된 예약 재확정 불가, 체크인 이후 취소 불가

### Accommodation (숙소 컨텍스트)
- **Aggregate Root**: Accommodation
- **포함 객체**: HostInfo, AccommodationSchedule 목록, PreemptionPolicy
- **책임**: 숙소 정보 관리, 예약 완료된 일정 메타정보 관리, Redis 키 생명주기 관리
- **불변조건**: 동일 숙소·동일 일정 더블 부킹 불가

### Transaction (결제 컨텍스트)
- **Aggregate Root**: Transaction
- **포함 객체**: TransactionDetail (Entity, 1..N), TransactionStatus, BookingReference
- **책임**: 결제 처리, 완료/실패 이벤트 발행, 취소 환불 원장 누적 관리, 환불 완료 시 상태 전이

#### TransactionDetail (Entity — Transaction 하위)
- **포함 정보**: 결제 상태(DetailPaymentStatus), 환불 상태(RefundStatus), 환불 금액(RefundAmount), 결제 원장 정보(LedgerInfo)
- **생성 시점**: 결제 완료 시 PAYMENT row 1건 생성, 고객 취소 환불 시 REFUND row 1건 추가 (한 번만 발생)
- **불변조건**: TransactionDetail row 는 수정 불가, 취소 이력은 append-only

#### Transaction 상태 흐름
```
결제완료(Paid) → 전체취소(FullyCancelled)   — 고객 요청 취소, 페널티 차감 후 잔액 환불 (한 번으로 종료)
             → 취소(Cancelled)             — Booking EXPIRED 확인 후 시스템 자동 환불
             → 실패(Failed)                — 결제 실패. 재시도는 신규 Transaction 생성
```
- 숙박 도메인은 날짜 단위 부분 취소를 허용하지 않음. 용어로서의 "부분 취소"는 수수료 차감 환불을 뜻하며 도메인 이벤트는 `TransactionFullyRefunded` 하나로 통일됨
- `FullyCancelled`: 고객 취소 환불 1회로 즉시 전이. 페널티 잔액은 호스트 몫으로 남아 추가 환불 대상이 아님

---

## 3. Domain Event 후보

| 이벤트 | 발생 시점 | 발행 주체 | 수신 주체 | Kafka 파티션 키 |
|--------|-----------|-----------|-----------|-----------------|
| `SchedulePreempted` (일정 선점됨) | 예약하기 클릭 시 | 숙소 컨텍스트 | - | - |
| `BookingInitiated` (예약 시작됨) | 예약 데이터 입력 시작 | 예약 컨텍스트 | - | - |
| `TransactionCompleted` (결제 완료됨) | 결제 성공 시 | 결제 컨텍스트 | 숙소 컨텍스트 | **BookingID** |
| `TransactionFailed` (결제 실패됨) | 결제 실패 시 | 결제 컨텍스트 | 예약 컨텍스트 | BookingID |
| `BookingConfirmed` (예약 확정됨) | 결제 완료 후 일정 확정 시 | 숙소 컨텍스트 | 예약 컨텍스트 | BookingID |
| `TransactionFullyRefunded` (환불 완료됨) | 고객 취소 환불 1회 처리 시 (페널티 차감 여부 무관) | 결제 컨텍스트 | 예약 컨텍스트, 숙소 컨텍스트 | BookingID |
| `SchedulePreemptionExpired` (선점 만료됨) | Redis TTL 만료 시 | 숙소 컨텍스트 | **예약 컨텍스트** | **BookingID** |
| `TransactionCancelled` (결제 취소됨) | Booking EXPIRED 확인 후 | 결제 컨텍스트 | 예약 컨텍스트 | BookingID |
| `BookingCancelled` (예약 취소됨) | 취소 요청 처리 시 | 예약 컨텍스트 | 숙소 컨텍스트, 결제 컨텍스트 | BookingID |
| `CheckInRecorded` (체크인 완료됨) | 체크인 처리 시 | 예약 컨텍스트 | - | - |
| `CheckOutRecorded` (체크아웃 완료됨) | 체크아웃 처리 시 | 예약 컨텍스트 | - | - |

---

## 4. 엔티티 / Value Object 후보

### 엔티티 (Entity)
| 이름 | 컨텍스트 | 책임 |
|------|----------|------|
| `Booking` | 예약 | 예약 원장, 상태 전이 관리 (REQUESTED → CONFIRMED/EXPIRED/CANCELLED → CHECKED_IN → CHECKED_OUT) |
| `Accommodation` | 숙소 | 숙소 정보, 일정/선점 정책 관리 |
| `AccommodationSchedule` | 숙소 | 확정된 예약 일정 메타정보 |
| `Transaction` | 결제 | 결제/환불 원장 관리, 상태 전이 (Paid → FullyCancelled 고객 취소 / Paid → Cancelled 시스템 취소) |
| `TransactionDetail` | 결제 | 결제·환불 row 이력, 원장 정보 (Transaction 하위 Entity) |

### Value Object (VO)
| 이름 | 컨텍스트 | 설명 |
|------|----------|------|
| `DateRange` | 예약, 숙소 | 체크인~체크아웃 날짜 범위 |
| `GuestInfo` | 예약 | 예약자 이름, 연락처, 인원 수 |
| `ScheduleKey` | 숙소 | Redis 키: `숙소ID + DateRange` / Redis Value: `BookingID` (TTL 만료 이벤트 발행 시 BookingID 추출용) |
| `PreemptionPolicy` | 숙소 | 선점 TTL, 숙소/이벤트별 정책 |
| `RefundAmount` | 결제 | 환불 금액, 통화, 환불 사유 (TransactionDetail 내 VO) |
| `LedgerInfo` | 결제 | 결제 원장 정보, PG사 거래 ID, 승인 번호 (TransactionDetail 내 VO) |

---

## 5. 규칙 분류

### 불변조건 (Invariant) - Aggregate에서 강제
- 동일 숙소·동일 일정에 확정된 예약이 두 개 이상 존재할 수 없다.
- 취소된 예약(`BookingCancelled`)은 재확정할 수 없다.
- 체크인(`CheckInRecorded`) 이후 취소할 수 없다.
- 체크인 없이 체크아웃할 수 없다.

### 정책 (Policy) - 이벤트/워크플로우에서 처리
- 선점 TTL 기본값: 1시간 (숙소별, 이벤트 기간별 조절 가능)
- 결제 실패 시 선점 키 유지 — TTL 만료 전까지 결제 재시도 가능
- 결제 재시도 시 신규 Transaction 생성 (기존 실패 Transaction 재사용 불가)
- TTL 만료 시 선점 자동 해제 (Redis 자동 만료) → Booking EXPIRED 전이
- 체크인 전 취소 수수료 정책 (숙소/호스트별 상이)

---

## 6. 트랜잭션 경계

### 선점 트랜잭션 (동기)
```
고객 "예약하기" 클릭
  → 예약 컨텍스트: 예약 데이터 생성
  → 숙소 컨텍스트: Redis 키 존재 확인 + 생성 (원자적)
  → 충돌 없으면: 선점 성공 → 예약 진행
  → 충돌 있으면: "이미 예약 중인 일정" 응답
```

### 확정 트랜잭션 (비동기 - Kafka)
```
결제 컨텍스트: TransactionCompleted 이벤트 발행
  → Kafka
  → 숙소 컨텍스트: 일정 "예약완료" 상태 생성
                    Redis 키 삭제
  → BookingConfirmed 이벤트 발행
  → 예약 컨텍스트: 예약 상태 "확정됨"으로 변경
```

### 실패 트랜잭션 (재시도 가능)
```
결제 컨텍스트: 결제 실패 감지 → TransactionFailed 발행
  → 예약 컨텍스트: Booking 상태 REQUESTED 유지 (재시도 가능 상태)
  → 숙소 컨텍스트: 선점 키 유지 (TTL 만료 전까지 재시도 허용)

재시도 시:
  → 결제 컨텍스트: 신규 Transaction 생성 후 결제 재요청
  → 성공 시: TransactionCompleted 흐름으로 이어짐
  → TTL 만료 시: SchedulePreemptionExpired → Booking EXPIRED (최종)
```

### 고객 요청 취소 트랜잭션 (동기)
```
고객: 예약 취소 요청 (전체 예약 단위, 날짜 선택 불가)
  → 예약 컨텍스트: 숙소 컨텍스트에 페널티 계산 요청
    (CalculateCancellationRefundUseCase — roomId, paidAmount, checkInDate)
  → 숙소 컨텍스트: AccommodationOperationPolicy 의 CancellationPenaltyTier 구간 탐색 →
    환불 금액 산출 (페널티 최대 50%)
  → 예약 컨텍스트: 결제 컨텍스트에 환불 요청
    (RefundTransactionUseCase.cancelWithPenalty — 산출된 refundAmount)
  → 결제 컨텍스트: TransactionDetail 에 REFUND row 1건 추가
                   Transaction 상태 → FullyCancelled (한 번으로 종료)
  → TransactionFullyRefunded 발행
  → 예약 컨텍스트 Kafka 수신: BookingOrder 상태 → CANCELLED, 확정 선점 해제 (멱등)
  → 숙소 컨텍스트 Kafka 수신: ConfirmedBookingDate 제거, 해당 날짜 재예약 가능
```

### 시스템 자동 취소 트랜잭션 (Booking EXPIRED)
```
Redis TTL 만료로 Booking EXPIRED 확정
  → 결제 컨텍스트: Transaction 상태 → Cancelled (paidAmount 전액 환불 row)
  → TransactionCancelled 발행 (확인용, 이미 EXPIRED 처리됨)
```

---

## 7. 선택한 방식 vs 버린 대안

### 선택: 숙소 도메인이 Redis 충돌 방지 계층 단일 관리

**이유**: 모든 예약 채널(자사 앱, OTA, 전화 예약)이 숙소 도메인을 통해 일정 충돌을 확인하므로 단일 진실 소스(Single Source of Truth) 보장. TTL 정책도 숙소 도메인이 직접 관리하여 일관성 유지.

### 버린 대안 1: 예약 도메인이 직접 중복 체크
- **이유**: 예약 도메인이 숙소 일정 데이터에 직접 의존하게 되어 컨텍스트 경계 침범. 여러 채널에서 인입 시 단일 소스 보장 어려움.

### 버린 대안 2: DB 비관적 락(Pessimistic Lock)으로 처리
- **이유**: 성능 병목 발생. 동시 예약 요청이 많은 인기 숙소에서 처리량 저하. 분산 환경에서 락 관리 복잡도 증가.

### 버린 대안 3: 숙소 도메인에서 DB로만 선점 상태 관리
- **이유**: Redis 없이 DB로만 관리 시 Check-Then-Act 사이의 경쟁 조건 해결 어려움. 응답 속도 저하.

---

## 8. 트레이드오프

| 결정 | 얻는 것 | 잃는 것 |
|------|---------|---------|
| Redis를 충돌 방지 단일 계층으로 사용 | 빠른 선점 처리, 자동 TTL 만료 | Redis 장애 시 예약 기능 전체 영향 |
| 숙소 도메인이 Redis 단일 관리 | 책임 명확, 단일 진실 소스 | 숙소 도메인의 역할 비대화 가능성 |
| Kafka 비동기 이벤트로 확정 처리 | 결제/숙소 도메인 간 결합도 감소 | 이벤트 유실/중복 수신 시 멱등성 처리 필요 |
| TTL을 숙소별 정책으로 분리 | 인기 숙소 공실 최소화 | 정책 관리 복잡도 증가 |

---

## 열린 질문 (Week2로 이월)

1. Redis 장애 시 Fallback 전략은 무엇인가? 예약 기능 전체 차단 vs DB Fallback
2. Kafka 이벤트 중복 수신 시 `BookingConfirmed` 멱등성을 어떻게 보장하는가?
3. 호스트가 이미 선점 중인 일정을 강제 차단할 경우 선점 고객에게 어떻게 보상하는가?
4. 외부 OTA 채널의 예약이 숙소 도메인을 거치지 않고 직접 인입되는 경우의 처리 방식은?

---

# Week3 신규 분석 — 날짜 단위 부분취소 도입

> Week2 결정("부분취소 = 전체 취소 + 페널티 차감 환불, 날짜 단위 부분취소 불허")을 정책 변경으로 뒤집고, 단일 예약 안에서 날짜별 활성/취소 상태를 관리하는 모델로 확장한다.

## 1. Bounded Context 변경 사항

| 컨텍스트 | 추가/변경된 책임 |
|---------|-----------------|
| 예약 (Booking) | `BookingOrder.partiallyCancel(itemId, dateRange)` 도입. `BookingOrderLineItem` 이 활성/취소 날짜 리스트와 날짜별 가격 스냅샷을 보유. 환불 금액 계산은 기존대로 예약이 수행 |
| 숙소 (Accommodation) | `AccommodationOperationPolicy` 안에 `PartialCancellationPolicy` 서브 객체 추가 (허용 여부, 가능 기간 D-N, 부분취소 페널티 비율). 부분취소 점유 해제 컨슈머 추가 |
| 결제 (Transaction) | 부분취소 환불 처리(`refundPartial`) 추가. 환불액·페널티액 분리 기록. 멱등성 키 컬럼 추가 |

기존 컨텍스트 경계는 유지하되, 모든 컨텍스트에 부분취소 관련 책임이 분산되어 추가된다.

## 2. Aggregate 변경

### `BookingOrder` (Aggregate Root)
- 새 메서드: `partiallyCancel(itemId: Long, range: DateRange, requestKey: String): PartialCancellationResult`
- 라인 아이템들의 활성 합이 0이면 자기 자신의 상태를 `CANCELLED` 로 전이.
- 활성 전체 = 요청 범위인 경우 내부에서 전체취소(`cancel()`) 흐름으로 위임 변환.

### `BookingOrderLineItem` (BookingOrder 하위 Entity)
- 새 필드:
  - `activeDateRanges: List<DateRange>` (현재 유효한 연속 구간들; 보통 1개)
  - `cancelledDateRanges: List<DateRange>` (이미 부분취소 처리된 구간들)
  - `dailyPriceSnapshots: List<DailyPrice>` (예약 시점 날짜별 가격, AttributeConverter JSON 저장)
- 기존 `dateRange` 필드는 **활성 구간**의 [first, last+1) 로 갱신.
- 새 메서드: `partiallyCancel(range, today, policy)` — 검증 + 활성/취소 리스트 갱신 + 환불 금액 산출.

### `Accommodation`
- `operationPolicy.partialCancellationPolicy` 서브 객체 보유.
- 호스트가 등록/수정 시 설정 가능. NULL 인 경우 부분취소 불가로 해석(도메인 규칙).

## 3. Domain Event 변경

| 이벤트 | 발생 시점 | 발행 주체 | 수신 주체 | Kafka key |
|--------|----------|----------|----------|-----------|
| `BookingPartiallyCancelledEvent` | 예약 부분취소 도메인 메서드 종료 후 (결제 환불 성공 후 발행) | 예약 컨텍스트 | 숙소 컨텍스트 (점유 해제) | bookingOrderId |

기존 `TransactionFullyRefundedEvent` 는 활성 전체 부분취소 = 전체취소 변환 시 그대로 발행된다.

## 4. 엔티티 / VO 추가

| 이름 | 컨텍스트 | 설명 |
|------|---------|------|
| `DailyPrice` | 예약 (VO) | `date: LocalDate, amount: Money` — 예약 시점 1박 가격 스냅샷 |
| `DailyPriceListConverter` | 예약 (Adapter) | `List<DailyPrice>` ↔ JSON 컬럼 (JPA AttributeConverter) |
| `PartialCancellationPolicy` | 숙소 (VO) | `enabled: Boolean, deadlineDaysBeforeCheckIn: Int, penaltyRatio: BigDecimal` |
| `PartialCancellationRequestKey` | 결제 (VO) | `hash(bookingOrderId + sortedCancelDates)` — 멱등성 키 |
| `PartialCancellationResult` | 예약 (VO) | `refundAmount, penaltyAmount, newActiveRange?, convertedToFullCancel: Boolean` |

## 5. 규칙 분류

### 불변조건 (Aggregate에서 강제)
- 부분취소 구간은 활성 구간의 **첫날 또는 마지막날 포함** + **연속**.
- 활성 ∪ 취소 = 원본 날짜 집합, 활성 ∩ 취소 = ∅.
- 체크인 시작 후 부분취소 불가 (모든 정책에 우선).
- 같은 요청키는 한 번만 처리.

### 정책 (호스트 설정 + 도메인 검증)
- 호스트의 `partialCancellationPolicy.enabled` = true 이고 NULL 아님.
- 요청 시점이 **원본 체크인 D-N** 이전 (단, 첫날 포함 부분취소로 체크인이 갱신된 경우 새 체크인 기준).
- 페널티 비율은 **요청 시점**의 호스트 정책 적용.

## 6. 트랜잭션 경계

### 부분취소 흐름 (동기 결제 + 비동기 숙소)

```
고객: 부분취소 요청 (bookingId, lineItemId, range)
  → 예약 컨텍스트 (1단계: 미리보기)
    1. BookingOrder 조회 + lineItem 검증
    2. 숙소 정책 조회 (partialCancellationPolicy)
    3. 도메인 검증: 첫날/마지막날 포함, 연속, D-N, 체크인 전, 활성 구간
    4. 환불액·페널티액 계산해 사용자에게 표시 (DB 변경 X)

  → 사용자 확정 후 (2단계: 실행, @Transactional)
    5. lineItem.partiallyCancel(range) 호출
       - 활성/취소 리스트 갱신
       - dateRange 갱신
       - lineItem 들의 활성 합 == 0 이면 BookingOrder.cancel() 호출
    6. 결제 컨텍스트.refundPartial(bookingId, refundAmount, penaltyAmount, requestKey)
       - 멱등성 키로 중복 차단 (이미 처리된 키는 같은 결과 반환)
       - TransactionDetail 에 PARTIAL_REFUND row 추가
    7. (commit 후) Kafka publish: BookingPartiallyCancelledEvent(bookingId, lineItemId, cancelledRange, requestKey)

  → 숙소 컨텍스트 (비동기 컨슈머)
    8. cancelledRange 안의 ConfirmedBookingDate 삭제 (멱등 처리)
    9. 실패 시 DLQ → 운영 재처리
```

DB 트랜잭션은 (5)(6)을 같이 묶고, Kafka 발행은 commit 후 별도 호출 (Q3-A 패턴 재사용: DB 서비스 / Kafka 서비스 분리 + 오케스트레이터).

## 7. 선택한 방식 vs 버린 대안

### 선택: `BookingOrderLineItem` 안에 활성/취소 리스트를 JSON 컬럼으로 보유

**이유**:
- 부분취소 단위가 라인 아이템(=한 방의 한 일정 구간)이며, 라인 아이템과 함께 로드/갱신되어야 일관성이 자연스러움.
- 집계/통계 쿼리는 현재 요구사항 외이므로 별도 테이블 분리는 YAGNI.
- 기존 `CancellationPenaltyTiersConverter` 패턴을 그대로 재사용해 일관성 확보.

### 버린 대안 1: 별도 `PartialCancellation` 엔티티 + 테이블
- **이유**: 조회/집계 가성비 vs 도메인 로딩 복잡도. 현재 요구사항에서 부분취소 통계가 없음.
- **트레이드오프**: 추후 운영 분석 필요 시 별도 집계 테이블/뷰로 처리.

### 버린 대안 2: 첫날 포함 부분취소 시 원본 체크인을 보존
- **이유**: 사용자 입장에서 "이제 5/13부터 묵는데 부분취소 마감이 5/10 기준이라 마감"이라는 비대칭이 발생. 새 체크인을 새 원본으로 보는 편이 더 자연스러움.
- **트레이드오프**: "원본 의도"의 추적 필요 시 `cancelledDateRanges` 로 복원 가능하나 별도 보관은 안 함.

### 버린 대안 3: 비연속 부분취소 허용 (가운데 구간)
- **이유**: 한 예약에 체크인/체크아웃이 두 번 발생하는 비즈니스 도메인 모순.
- **트레이드오프**: 사용자가 가운데 N일만 빼고 싶다면 "전체 취소 후 양 끝 두 건 재예약" 흐름으로 유도.

### 버린 대안 4: 결제 멱등성을 outbox + 트랜잭션 ID로 처리
- **이유**: 학습 프로젝트 범위에서 `hash(예약ID + 취소날짜)` 요청키 + DB unique constraint 만으로 충분. 같은 요청은 같은 결과를 반환.
- **트레이드오프**: 동일 라인 아이템에 동일 날짜를 두 번 부분취소하려는 시도는 "이미 취소됨"으로 거절되어 보호.

## 8. 트레이드오프

| 결정 | 얻는 것 | 잃는 것 |
|------|---------|---------|
| 활성/취소 리스트를 JSON 컬럼에 저장 | 라인 아이템 단일 로딩, 트랜잭션 단순 | 집계 쿼리 불가, JSON 변경 추적 어려움 |
| 첫날 포함 시 새 체크인 = 새 원본 | 사용자 직관 일치, D-N 정책의 의미 보존 | "원래 며칠짜리였나" 추적은 활성+취소 리스트 합쳐 계산 |
| 호스트가 정책 변경 위험 부담 (요청 시점 정책 적용) | 정책 일원화, 모델 단순 | 호스트가 사후 강화하면 사용자 환불 줄어듦 (운영 분쟁) |
| 결제 동기 + 숙소 비동기 + DLQ | 결제 일관성 즉시 보장, 숙소 점유 해제는 결과적 일관성 | DLQ 운영 가이드 필요. 일시적으로 결제는 환불됐지만 숙소 점유는 살아 있는 시간 |
| 멱등성 키 = `hash(예약ID + 날짜)` | 별도 outbox 없이 중복 보호 | 같은 사용자가 다른 의도로 동일 키 재발급 시 의도와 다른 동작 — 그러나 같은 결과라 무해 |