# 📋 ERD (Entity Relationship Diagram)

## 🧑‍💻 **User** (유저)
| Column            | Type                           | Description                |
|-------------------|--------------------------------|----------------------------|
| 🆔 **id**         | `integer`                      | 유저 ID                     |
| ✏️ **username**   | `string`                       | 사용자 이름                 |
| 📧 **email**      | `string`                       | 이메일                      |
| 🔑 **password**   | `string`                       | 비밀번호                    |
| 📞 **phone_number**| `string`                      | 핸드폰 번호                 |
| 🆔 **kakaoId**    | `string`                       | 카카오 ID                   |
| 💳 **host_bank_account** | `string`                | 호스트 정산 계좌            |
| 🕒 **last_login** | `date`                         | 마지막 로그인 시간          |
| 🔐 **role**       | `enum('user', 'host', 'admin')`| 계정 권한                   |

## 🏠 **Space** (공간)
| Column            | Type                           | Description                |
|-------------------|--------------------------------|----------------------------|
| 🆔 **id**         | `integer`                      | 공간 ID                     |
| 🏷️ **name**       | `string`                       | 공간 이름                   |
| 📍 **location**   | `string`                       | 공간 위치                   |
| 📝 **description**| `string`                       | 공간 설명                   |
| 💰 **price**      | `integer`                      | 가격                        |
| 💸 **discount**   | `integer`                      | 할인 가격                   |
| 🛠️ **amenities**  | `string`                       | 편의 시설                   |
| 🧹 **clean_time** | `number`                       | 청소 시간                   |
| 🚦 **status**     | `enum('available', 'unavailable')` | 공간 상태 (예약 여부)    |
| 🔓 **is_open**    | `boolean`                      | 오픈 상태                   |
| 🖼️ **img**        | `image`                        | 이미지                      |
| 🆔 **id (user)**  | `integer`                      | 유저 ID (외래키)            |

## 🗓️ **Booking** (예약)
| Column            | Type                           | Description                |
|-------------------|--------------------------------|----------------------------|
| 🆔 **id**         | `integer`                      | 예약 ID                     |
| 📅 **start_date** | `date`                         | 예약일                      |
| 🕒 **start_time** | `time`                         | 시작 시간                   |
| 🕒 **end_time**   | `time`                         | 종료 시간                   |
| 🚦 **status**     | `enum('pending', 'approved', 'cancelled', 'completed')` | 예약 상태 |
| 🆔 **id (user)**  | `integer`                      | 유저 ID (외래키)            |
| 🆔 **id (space)** | `integer`                      | 공간 ID (외래키)            |

## 📝 **Review** (리뷰)
| Column            | Type                           | Description                |
|-------------------|--------------------------------|----------------------------|
| 🆔 **id**         | `integer`                      | 리뷰 ID                     |
| 💬 **comment**    | `text`                         | 리뷰 내용                   |
| 🆔 **id (user)**  | `integer`                      | 유저 ID (외래키)            |
| 🆔 **id (space)** | `integer`                      | 공간 ID (외래키)            |

## 🎟️ **Coupon** (쿠폰)
| Column            | Type                           | Description                |
|-------------------|--------------------------------|----------------------------|
| 🆔 **id**         | `integer`                      | 쿠폰 ID                     |
| 🔢 **code**       | `string`                       | 쿠폰 코드                   |
| 💸 **discount_amount** | `integer`                  | 할인 금액                   |
| 📅 **expiration_date** | `date`                     | 쿠폰 만료일                 |
| ✅ **is_active**  | `boolean`                      | 쿠폰 활성 상태              |
| ❌ **is_used**    | `boolean`                      | 쿠폰 사용 여부              |
| 🆔 **id (user)**  | `integer`                      | 유저 ID (외래키)            |
| 🆔 **id (payment)** | `integer`                    | 결제 ID (외래키)            |

## 💳 **Payment** (결제)
| Column            | Type                           | Description                |
|-------------------|--------------------------------|----------------------------|
| 🆔 **id**         | `integer`                      | 결제 ID                     |
| 💰 **amount**     | `integer`                      | 결제 금액                   |
| 🚦 **status**     | `enum('completed', 'pending', 'failed', 'refunded')` | 결제 상태 |
| 🆔 **id (booking)**| `integer`                     | 예약 ID (외래키)            |

---

| **모델**   | **관계**        | **연결 모델** | **관계 설명**                           |
|------------|-----------------|----------------|-----------------------------------------|
| User       | 1:N             | Review         | 1명의 유저는 여러 리뷰를 남길 수 있다.   |
| User       | 1:N             | Booking        | 1명의 유저는 여러 예약을 할 수 있다.    |
| User       | 1:N             | Payment        | 1명의 유저는 여러 결제를 할 수 있다.    |
| User       | 1:N             | Coupon         | 1명의 유저는 여러 쿠폰을 가질 수 있다.   |
| Category   | 1:N             | Space          | 1개의 카테고리는 여러 공간을 가질 수 있다. |
| Space      | 1:N             | Review         | 1개의 공간은 여러 리뷰를 받을 수 있다.   |
| Space      | 1:N             | Booking        | 1개의 공간은 여러 예약을 받을 수 있다.   |
| Space      | M:N             | Tag            | 여러 공간은 여러 태그를 가질 수 있다.   |
| Review     | N:1             | User           | 여러 리뷰는 1명의 유저와 연결된다.       |
| Review     | N:1             | Space          | 여러 리뷰는 1개의 공간과 연결된다.       |
| Payment    | N:1             | User           | 여러 결제는 1명의 유저와 연결된다.       |
| Booking    | N:1             | User           | 여러 예약은 1명의 유저와 연결된다.       |
| Booking    | N:1             | Space          | 여러 예약은 1개의 공간과 연결된다.       |
| Coupon     | N:1             | User           | 여러 쿠폰은 1명의 유저와 연결된다.       |
| Tag        | M:N             | Space          | 여러 태그는 여러 공간과 연결된다.         |
