- [Documentation](#documentation)
  - [DI (Dependency Injection)](#di-dependency-injection)
- [NestJS Devtools](#nestjs-devtools)
  - [Dependency Graph](#dependency-graph)
  - [Provider inspector](#provider-inspector)
- [Func](#func)
  - [Auth](#auth)
    - [OAuth2](#oauth2)
  - [Module structure](#module-structure)
- [Techniques](#techniques)
  - [Database](#database)
    - [ORM Integration - Prisma](#orm-integration---prisma)
    - [GraphQL](#graphql)

<br>
<br>

# Documentation 
https://docs.nestjs.com/

## DI (Dependency Injection)
DI = cách đưa (inject) các dependency vào class thay vì class tự tạo ra chúng.

❌ Không dùng DI (coupling chặt)
```
class OrderService {
  private payment = new PaymentService();

  pay() {
    this.payment.charge();
  }
}
```

👉 Vấn đề:

Khó test (mock cực mệt)

Đổi PaymentService là phải sửa code

Coupling cao

✅ Dùng DI
```
class OrderService {
  constructor(private payment: PaymentService) {}

  pay() {
    this.payment.charge();
  }
}
```

👉 Lợi ích:

Loose coupling

Dễ test, dễ thay thế implementation

Code mở rộng tốt hơn

📌 Cốt lõi của DI:

Class chỉ biết mình cần cái gì, không quan tâm ai tạo ra nó.

2️⃣ DI trong NestJS là gì?

NestJS có sẵn DI Container (giống Spring của Java).

Nest sẽ:

Tạo instance của provider

Quản lý vòng đời (lifecycle)

Inject đúng dependency khi cần

👉 Dev không cần new nữa.

3️⃣ DI trong NestJS hoạt động như thế nào?

🔹 Bước 1: Khai báo Provider

```
@Injectable()
export class CatsService {
  findAll() {
    return ['Tom', 'Jerry'];
  }
}
```
@Injectable() → báo cho Nest biết class này có thể được inject

🔹 Bước 2: Đăng ký Provider trong Module
```
@Module({
  providers: [CatsService],
})
export class CatsModule {}
```
👉 Lúc này DI container mới biết CatsService tồn tại

🔹 Bước 3: Inject vào nơi sử dụng
```
@Controller('cats')
export class CatsController {
  constructor(private catsService: CatsService) {}

  @Get()
  findAll() {
    return this.catsService.findAll();
  }
}
```

👉 NestJS sẽ:

Tự tạo CatsService

Inject vào constructor của controller

4️⃣ So sánh DI thuần vs DI trong NestJS

| Tiêu chí          | DI thuần    | DI trong NestJS                 |
| ----------------- | ----------- | ------------------------------- |
| Tạo instance      | Tự viết tay | Nest lo                         |
| Quản lý lifecycle | Không       | Có                              |
| Scope             | Không rõ    | Singleton / Request / Transient |
| Config            | Thủ công    | Module-based                    |
| Test              | Khó         | Rất dễ mock                     |

5️⃣ Provider Scope trong NestJS

| Scope       | Ý nghĩa                         |
| ----------- | ------------------------------- |
| `DEFAULT`   | Singleton (mặc định)            |
| `REQUEST`   | Mỗi request 1 instance          |
| `TRANSIENT` | Mỗi lần inject tạo instance mới |
```ts
@Injectable({ scope: Scope.REQUEST })
export class RequestLoggerService {}
```

6️⃣ Custom Provider (DI nâng cao)

🔹 Value provider

🔹 Class provider (đổi implementation)

🔹 Factory provider

7️⃣ Tại sao NestJS bắt buộc DI?

👉 Vì NestJS theo triết lý:

OOP

SOLID (đặc biệt là D – Dependency Inversion)

Enterprise-ready

📌 Controller → chỉ xử lý HTTP

📌 Service → chỉ xử lý business logic

📌 Mọi thứ kết nối qua DI

(cheat sheet)

- DI = Inject dependency thay vì new

- NestJS DI = có sẵn container + lifecycle

- @Injectable() → đánh dấu provider

- Module → đăng ký provider

- Constructor → nơi inject

- Dễ test, dễ mở rộng, code sạch

---

# NestJS Devtools
## Dependency Graph
👉 Hiển thị toàn bộ graph DI của app:
- Module nào import module nào
- Provider nào inject provider nào
- Circular dependency (vòng lặp)
- Provider scope (Singleton / Request / Transient)
## Provider inspector
Cho mỗi provider, thấy được:
- Scope
- Inject vào đâu
- Được inject từ đâu
- Có bị override không (testing / module khác)

# Func
## Auth 
### OAuth2 
// npm install @nestjs/passport passport passport-oauth2
// npm install -D @types/passport-oauth2
WEB SPA Authorization Code Flow 
OAuth 2.0 Authorization Code + PKCE + OIDC

Flow tóm tắt:
React SPA
  → redirect user đến /authorize
  → login + consent
  → redirect về SPA với ?code=
  → SPA gọi /token (kèm code_verifier)
  → nhận access_token (+ id_token)

## Module structure
```
Controller / Resolver
        ↓
Service (business logic)
        ↓
Repository (Mongo access)
        ↓
Mongoose / Mongo Driver
```

❌ Tránh

Gọi Model trực tiếp trong Controller

Query Mongo rải rác khắp project

```
src/
 └── users/
     ├── users.module.ts
     ├── users.controller.ts
     ├── users.service.ts
     ├── users.repository.ts
     ├── schemas/user.schema.ts
     └── dto/
```
👉 1 module = 1 bounded context

# Techniques
## Database
### ORM Integration - Prisma
- Prisma – recommend (2025–2026)
Prisma = Data layer (typed DB client)

| Tiêu chí       | **TypeORM** | **Sequelize** | **Prisma** |
| -------------- | ----------- | ------------- | ---------- |
| Ngôn ngữ gốc   | TypeScript  | JavaScript    | TypeScript |
| NestJS fit     | ⭐⭐⭐⭐⭐       | ⭐⭐⭐           | ⭐⭐⭐⭐       |
| Type safety    | ⭐⭐⭐⭐        | ⭐⭐            | ⭐⭐⭐⭐⭐      |
| Migration      | ⚠️ Yếu       | ✅ Rất ổn      | ⭐⭐⭐⭐⭐      |
| Query phức tạp | ⚠️           | ✅             | ⚠️          |
| Performance    | ⚠️           | ✅             | ⭐⭐⭐⭐       |
| Learning curve | Dễ          | Trung bình    | Trung bình |
| Future         | ⚠️           | Ổn            | 🚀 Rất sáng |

- Kiến trúc lai (BEST PRACTICE)
```
Controller
   ↓
Service
   ↓
Repository
   ↓
[ Prisma ] OR [ Raw SQL (node-mssql) ]
```
### GraphQL 
GraphQL = API layer (query contract cho client)
architecture (production)
```
React / Mobile
     ↓
GraphQL BFF
     ↓
Service layer
     ↓
Prisma (CRUD)
OR
Raw SQL (critical path)
```
- ✅ KHI NÀO NÊN DÙNG GRAPHQL

1️⃣ UI phức tạp, nhiều màn hình

👉 Lý do số 1

React / Mobile

Nhiều component cần data khác nhau

Tránh:

over-fetch

gọi nhiều API

Ví dụ

Product detail (TMĐT)

Dashboard

Profile + activity + stats

✔ GraphQL sinh ra cho case này

2️⃣ Nhiều loại client dùng chung API

Web

Mobile

Tablet

Partner app

👉 Mỗi client query đúng data nó cần

3️⃣ Read-heavy system

Xem danh sách

Tìm kiếm

Lịch sử giao dịch

Feed / timeline

✔ GraphQL rất mạnh cho READ

4️⃣ Backend phức tạp, frontend muốn “đơn giản”

Microservices

Nhiều data source (SQL, Mongo, API ngoài)

👉 GraphQL làm BFF (Backend for Frontend)

Frontend → GraphQL → N services

5️⃣ Muốn API “tự document”

Schema = documentation

Không cần Swagger dài lê thê

6️⃣ Sản phẩm phát triển nhanh

UI thay đổi liên tục

Không muốn version API (/v1 /v2)

👉 GraphQL evolve schema không breaking

❌ KHI KHÔNG NÊN DÙNG GRAPHQL
1️⃣ Money movement / nghiệp vụ critical

❌ Payment
❌ Chuyển tiền
❌ Settlement

👉 Cần:

Audit log

Idempotency

Rate limit theo action

➡ REST / gRPC phù hợp hơn

2️⃣ Write-heavy system

Ghi dữ liệu liên tục

Event-driven

👉 GraphQL mutation không tối ưu

3️⃣ Cần cache HTTP mạnh

CDN cache

GET cache

👉 REST dễ hơn GraphQL

4️⃣ Team chưa quen

Dễ lạm dụng

Query quá nặng

Security risk

5️⃣ DB query cực phức tạp

Report

Analytics

Stored procedure

👉 SQL thuần / REST tốt hơn

🛒 TMĐT – dùng GraphQL thế nào?

| Phần          | GraphQL  |
| ------------- | -------- |
| Product       | ✅        |
| Search        | ✅        |
| Cart          | ✅        |
| Order history | ✅        |
| Checkout      | ❌ (REST) |
| Payment       | ❌        |

🏦 Fintech – dùng GraphQL thế nào?

| Phần                | GraphQL |
| ------------------- | ------- |
| Dashboard           | ✅       |
| Balance             | ✅       |
| Transaction history | ✅       |
| Transfer money      | ❌       |
| KYC                 | ❌       |



🧠 Decision table (chốt nhanh)

| Câu hỏi               | Nếu “Có”  |
| --------------------- | --------- |
| UI phức tạp?          | ✅ GraphQL |
| Nhiều client?         | ✅ GraphQL |
| Read nhiều hơn write? | ✅ GraphQL |
| Payment / money?      | ❌ GraphQL |
| Audit nghiêm ngặt?    | ❌ GraphQL |

🏆 Best practice kiến trúc (thực tế)

👉 Hybrid là tốt nhất

GraphQL → UI / Read
REST/gRPC → Write / Command

🔥 TL;DR (1 câu)

GraphQL dùng cho READ + UI phức tạp,
không dùng cho tiền bạc & nghiệp vụ critical