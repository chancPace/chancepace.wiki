# 공간 대여 서비스 데이터베이스 모델 정의

## 모델 및 컬럼 정의

| 모델     | 컬럼명            | 데이터 타입          | 설명                                      | allowNull |
|----------|-------------------|----------------------|-------------------------------------------|-----------|
| **User (사용자)**     | id                | INTEGER              | 사용자 고유 ID (기본 키, 자동 증가)      | false     |
|          | username          | STRING(50)           | 사용자 이름 (고유)                       | false     |
|          | email             | STRING(100)          | 사용자 이메일 (고유)                     | true     |
|          | password          | STRING(255)          | 사용자 비밀번호                           | true      | <!-- 카카오 로그인 시 필요 없음 -->
|          | phone_number      | STRING(15)           | 사용자 전화번호                          | true      |
|          | kakaoId           | STRING(50)           | 카카오톡 고유 ID                          | true      | <!-- 카카오 로그인 시 사용 -->
|          | createdAt         | DATE                 | 계정 생성일 (자동으로 관리됨)            | false     |
|          | updatedAt         | DATE                 | 계정 수정일 (자동으로 관리됨)            | false     |
|----------|-------------------|----------------------|-------------------------------------------|-----------|
| **Host (호스트)**     | id                | INTEGER              | 호스트 고유 ID (기본 키, 자동 증가)      | false     |
|          | userId            | INTEGER              | 사용자 ID (외래 키, User 모델 참조)     | false     |
|          | bio               | TEXT                 | 호스트 설명 (자기소개)                   | true      |
|          | createdAt         | DATE                 | 호스트 생성일 (자동으로 관리됨)          | false     |
|          | updatedAt         | DATE                 | 호스트 수정일 (자동으로 관리됨)          | false     |
|----------|-------------------|----------------------|-------------------------------------------|-----------|
| **Space (공간)**    | id                | INTEGER              | 공간 고유 ID (기본 키, 자동 증가)       | false     |
|          | hostId            | INTEGER              | 호스트 ID (외래 키, Host 모델 참조)     | false     |
|          | name              | STRING(100)          | 공간 이름                                 | false     |
|          | location          | STRING(255)          | 공간 위치                                 | false     |
|          | description       | TEXT                 | 공간 설명                                 | true      |
|          | price             | DECIMAL(10, 2)       | 공간 대여 가격                           | false     |
|          | amenities         | TEXT                 | 편의 시설 (쉼표로 구분된 목록 등)       | true      |
|          | status            | ENUM('available', 'unavailable') | 공간 상태 (예약 가능 여부)     | false     |
|          | createdAt         | DATE                 | 공간 생성일 (자동으로 관리됨)            | false     |
|          | updatedAt         | DATE                 | 공간 수정일 (자동으로 관리됨)            | false     |
|----------|-------------------|----------------------|-------------------------------------------|-----------|
| **Booking (예약)**  | id                | INTEGER              | 예약 고유 ID (기본 키, 자동 증가)       | false     |
|          | spaceId           | INTEGER              | 공간 ID (외래 키, Space 모델 참조)      | false     |
|          | userId            | INTEGER              | 사용자 ID (외래 키, User 모델 참조)     | false     |
|          | startDate         | DATE                  | 예약 시작일                               | false     |
|          | endDate           | DATE                  | 예약 종료일                               | false     |
|          | status            | ENUM('pending', 'approved', 'cancelled', 'completed') | 예약 상태   | false     |
|          | createdAt         | DATE                 | 예약 생성일 (자동으로 관리됨)            | false     |
|          | updatedAt         | DATE                 | 예약 수정일 (자동으로 관리됨)            | false     |
|----------|-------------------|----------------------|-------------------------------------------|-----------|
| **Payment (결제)**  | id                | INTEGER              | 결제 고유 ID (기본 키, 자동 증가)       | false     |
|          | bookingId         | INTEGER              | 예약 ID (외래 키, Booking 모델 참조)    | false     |
|          | amount            | DECIMAL(10, 2)       | 결제 금액                                 | false     |
|          | status            | ENUM('completed', 'pending', 'failed','refunded') | 결제 상태   | false     |
|          | createdAt         | DATE                 | 결제 생성일 (자동으로 관리됨)            | false     |
|          | updatedAt         | DATE                 | 결제 수정일 (자동으로 관리됨)            | false     |
|----------|-------------------|----------------------|-------------------------------------------|-----------|
| **Review (리뷰)**   | id                | INTEGER              | 리뷰 고유 ID (기본 키, 자동 증가)       | false     |
|          | spaceId           | INTEGER              | 공간 ID (외래 키, Space 모델 참조)      | false     |
|          | userId            | INTEGER              | 사용자 ID (외래 키, User 모델 참조)     | false     |
|          | rating            | INTEGER              | 별점 (1~5)                                | false     |
|          | comment           | TEXT                 | 리뷰 내용                                 | true      |
|          | createdAt         | DATE                 | 리뷰 생성일 (자동으로 관리됨)            | false     |
|          | updatedAt         | DATE                 | 리뷰 수정일 (자동으로 관리됨)            | false     |

## 모델 간의 관계

| 모델 1  | 관계 유형  | 모델 2  | 관계 설명                                    |
|---------|------------|---------|-----------------------------------------------|
| User    | 1:1        | Host    | 사용자 하나는 하나의 호스트를 가질 수 있다. |
| Host    | 1:N        | Space   | 하나의 호스트는 여러 개의 공간을 가질 수 있다.|
| User    | 1:N        | Booking  | 하나의 사용자는 여러 개의 예약을 할 수 있다.  |
| Space   | 1:N        | Booking  | 하나의 공간은 여러 개의 예약을 가질 수 있다.  |
| Booking | 1:1        | Payment  | 예약 하나는 하나의 결제를 가질 수 있다.     |
| Space   | 1:N        | Review   | 하나의 공간은 여러 개의 리뷰를 가질 수 있다. |
| User    | 1:N        | Review   | 하나의 사용자는 여러 개의 리뷰를 작성할 수 있다. |

## 설명
- 각 모델은 관련된 컬럼과 데이터 타입을 포함하고 있으며, 이를 통해 필요한 데이터를 구조화하여 저장할 수 있다.
- `allowNull` 속성은 각 컬럼이 비어있을 수 있는지 여부를 정의한다. `false`인 경우 해당 컬럼은 반드시 값을 가져야 하며, `true`인 경우 비어있을 수 있다.
- 관계는 사용자와 호스트, 공간, 예약, 결제 및 리뷰 간의 관계를 정의하여 데이터베이스가 어떻게 상호작용하는지를 보여준다.
- 이러한 관계를 통해 데이터의 무결성을 유지하고, 복잡한 쿼리를 쉽게 처리할 수 있다.

## 카카오톡 로그인 흐름 🔑
1. **로그인 요청**: 사용자가 카카오톡 로그인을 선택하면, 카카오 API로 인증 요청을 보냄.
2. **사용자 정보 요청**: 인증이 완료되면, 카카오는 사용자의 고유 ID(카카오 ID), 이메일 등의 정보를 반환함.
3. **데이터베이스 확인**: 반환된 정보를 기반으로 데이터베이스에서 사용자가 존재하는지 확인함.
   - **기존 사용자**: 로그인 처리.
   - **신규 사용자**: 데이터베이스에 사용자 정보를 저장함.
4. **세션 생성**: 로그인 후 세션을 생성하여 사용자가 서비스를 이용할 수 있도록 함.

## 주의사항 ⚠️
- 카카오톡 로그인 정보를 저장할 때, 보안 및 개인정보 보호를 철저히 지켜야 해.
- 필요할 경우 카카오 API에서 제공하는 OAuth 2.0 인증을 통해 추가적인 보안 절차를 구현할 수 있어.

---
