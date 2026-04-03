# ZeroTax Web App – Kiến trúc hệ thống, database schema, sitemap và kế hoạch demo cho nhà đầu tư

## 1. Mục tiêu tài liệu

Tài liệu này đề xuất kiến trúc hệ thống cho web app **ZeroTax** ở giai đoạn Early, nhằm phục vụ đồng thời 3 mục tiêu:

1. Có một kiến trúc đủ rõ ràng để đội Dev triển khai nhanh.
2. Có một cấu trúc sản phẩm đủ thuyết phục để trình bày với nhà đầu tư.
3. Có một nền tảng kỹ thuật đủ an toàn để mở rộng từ bản demo sang MVP production.

---

## 2. Tóm tắt bài toán sản phẩm

### 2.1. Bối cảnh kinh doanh
ZeroTax là một nền tảng giúp khách sạn, công ty du lịch và khách hàng doanh nghiệp quản lý đúng luồng:

- booking / order
- payment / reconciliation
- invoice request
- invoice issuance
- document compliance
- audit trail

Bài toán cốt lõi là:

- xác định **ai là bên mua thực tế**
- xác định **ai là bên thanh toán**
- xác định **pháp nhân nào được xuất hóa đơn**
- lưu trữ đủ **hồ sơ chứng từ** để kiểm tra và đối soát
- giảm rủi ro sai hóa đơn, sai pháp nhân, sai quy trình thuế

### 2.2. Giá trị cốt lõi
ZeroTax nên được định vị là một **compliance workflow platform** cho ngành khách sạn / du lịch / B2B travel operations, thay vì chỉ là một phần mềm “xuất hóa đơn”.

### 2.3. Nhóm người dùng chính

1. **Internal Admin / Super Admin**
   - quản trị tenant, cấu hình hệ thống, giám sát toàn cục

2. **Sales / Booking Operations**
   - tạo booking, sửa booking, kiểm tra khách hàng, gửi yêu cầu hóa đơn

3. **Finance / Accounting**
   - xác nhận thanh toán, duyệt hồ sơ, phát hành hóa đơn, đối soát

4. **Approver / Manager**
   - duyệt các trường hợp rủi ro hoặc sai lệch

5. **Client / Agency Portal User**
   - gửi thông tin công ty, upload hồ sơ, yêu cầu hóa đơn, theo dõi trạng thái

---

## 3. Giả định thiết kế cho giai đoạn Early

Để vừa nhanh vừa đủ chắc, tài liệu này dùng các giả định sau:

- Bản đầu tiên là **web app multi-tenant**.
- Kiến trúc nên là **modular monolith** trước, chưa cần microservices.
- Tích hợp với PMS / ERP / e-invoice / payment gateway ở giai đoạn đầu có thể **mock hoặc async job-based**.
- Hệ thống cần có **audit log**, **role-based access control**, **document storage**, **approval workflow** ngay từ bản demo.
- Hệ thống tối ưu cho **demo nhanh + MVP upgrade path**, không tối ưu cho quy mô cực lớn ở thời điểm đầu.

Lý do chọn hướng này:

- nhanh phát triển
- dễ debug
- dễ demo
- ít DevOps burden
- vẫn đủ khả năng scale giai đoạn seed / pre-seed / early revenue

---

## 4. Tính năng cần thiết

## 4.1. Core MVP features

### A. Tenant & Organization Management
- tạo tenant / organization
- quản lý hồ sơ công ty
- quản lý pháp nhân / legal entity
- cấu hình địa chỉ, mã số thuế, thông tin xuất hóa đơn

### B. User, Role, Permission
- đăng nhập
- quản lý người dùng
- phân quyền theo vai trò
- phân quyền theo phạm vi dữ liệu

### C. Customer / Company Profile Management
- tạo hồ sơ khách hàng doanh nghiệp
- lưu thông tin người liên hệ
- lưu danh sách pháp nhân liên quan
- kiểm tra trạng thái đủ hồ sơ / thiếu hồ sơ

### D. Booking / Order Management
- tạo booking
- gắn booking với customer / agency / payer
- quản lý line items
- quản lý trạng thái booking
- liên kết booking với thanh toán và hóa đơn

### E. Payment Management
- ghi nhận thanh toán
- map payment vào booking
- partial payment / full payment
- đối soát cơ bản
- cảnh báo mismatch giữa payer và invoice entity

### F. Invoice Request Workflow
- tạo yêu cầu xuất hóa đơn
- chọn pháp nhân nhận hóa đơn
- khai báo chứng từ đính kèm
- validate logic trước khi submit
- theo dõi trạng thái request

### G. Approval Workflow
- rule-based approval
- yêu cầu duyệt khi:
  - người thanh toán khác pháp nhân nhận hóa đơn
  - chứng từ thiếu
  - booking có thay đổi sau thanh toán
  - dữ liệu thuế không hợp lệ

### H. Invoice Issuance
- tạo hóa đơn từ invoice request đã duyệt
- lưu invoice number / issue date / status
- lưu file PDF/XML hoặc external reference từ e-invoice provider
- hỗ trợ adjustment / cancellation / replacement ở mức dữ liệu

### I. Document Management
- upload tài liệu
- versioning cơ bản
- link document với booking / invoice request / invoice
- trạng thái verify
- lưu metadata + checksum

### J. Audit Log & Activity Timeline
- ai tạo / sửa / duyệt / từ chối / phát hành
- lưu before/after snapshot cho hành động quan trọng
- timeline theo từng booking hoặc invoice request

### K. Dashboard & Reporting
- số booking chờ hóa đơn
- số invoice request pending
- tỷ lệ approve / reject
- mismatch cases
- doanh thu đã đối soát / chưa đối soát

### L. Client / Agency Portal
- xem booking của mình
- gửi invoice request
- upload chứng từ
- xem lịch sử xử lý
- tải hóa đơn

---

## 4.2. Nice-to-have features cho phase sau

- OCR / AI đọc chứng từ
- tax rule engine nâng cao
- automated reconciliation từ bank statement
- API public cho đối tác lớn
- SLA monitoring theo account
- workflow builder no-code cho finance team
- analytics nâng cao theo tenant / segment
- notification center đa kênh (email / SMS / Zalo / Slack)

---

## 5. Đề xuất kiến trúc tổng thể

## 5.1. Kiến trúc được khuyến nghị

### Frontend
- **Next.js + TypeScript**
- UI library: **Tailwind CSS + component system**
- Form handling: React Hook Form + Zod
- State/data fetching: TanStack Query

### Backend
- **NestJS + TypeScript**
- kiến trúc **modular monolith**
- REST API trước, event-driven nội bộ cho async processing

### Database
- **PostgreSQL**

### Cache / Queue
- **Redis**
- **BullMQ** cho background jobs

### Object Storage
- **S3 / MinIO** cho file chứng từ, PDF, XML

### Authentication
- email/password hoặc SSO phase sau
- JWT + refresh token
- RBAC + tenant scoping

### Infrastructure
- Dockerized services
- deploy trên 1 cloud phổ biến: AWS / GCP / Azure / DigitalOcean / Hetzner
- reverse proxy: Nginx hoặc cloud load balancer

### Observability
- structured logs
- error tracking
- metrics cơ bản
- health checks

---

## 5.2. Vì sao không nên dùng microservices ngay

Ở giai đoạn Early, microservices thường làm tăng:

- độ phức tạp triển khai
- chi phí DevOps
- khó demo end-to-end
- khó maintain với team nhỏ

Trong khi đó, ZeroTax ở giai đoạn đầu cần nhất:

- tốc độ shipping
- tính nhất quán dữ liệu
- flow nghiệp vụ rõ ràng
- demo ổn định

Vì vậy, **modular monolith + queue + integration adapters** là điểm cân bằng tốt nhất.

---

## 6. System Architecture Diagram

```mermaid
flowchart TB
    subgraph U[Users]
        A1[Super Admin]
        A2[Sales / Ops]
        A3[Finance / Accounting]
        A4[Approver / Manager]
        A5[Client / Agency]
    end

    subgraph FE[Frontend Layer]
        B1[Admin Web App\nNext.js]
        B2[Client Portal\nNext.js]
    end

    subgraph EDGE[Edge / Access]
        C1[CDN / WAF]
        C2[Load Balancer / Reverse Proxy]
        C3[Auth / Session / JWT]
    end

    subgraph BE[Backend Application - NestJS Modular Monolith]
        D1[API Gateway Layer]
        D2[Auth Module]
        D3[Tenant & Org Module]
        D4[User / Role / Permission Module]
        D5[Customer & Legal Entity Module]
        D6[Booking Module]
        D7[Payment Module]
        D8[Invoice Request Module]
        D9[Approval Workflow Module]
        D10[Invoice Module]
        D11[Document Module]
        D12[Reporting Module]
        D13[Audit Log Module]
        D14[Integration Adapter Module]
        D15[Notification Module]
    end

    subgraph DATA[Data Layer]
        E1[(PostgreSQL)]
        E2[(Redis)]
        E3[(BullMQ Jobs)]
        E4[(S3 / MinIO)]
    end

    subgraph EXT[External Systems]
        F1[PMS / Booking Source]
        F2[ERP / Accounting]
        F3[e-Invoice Provider]
        F4[Payment Gateway / Bank Feed]
        F5[Email / SMS Provider]
    end

    A1 --> B1
    A2 --> B1
    A3 --> B1
    A4 --> B1
    A5 --> B2

    B1 --> C1 --> C2 --> C3 --> D1
    B2 --> C1

    D1 --> D2
    D1 --> D3
    D1 --> D4
    D1 --> D5
    D1 --> D6
    D1 --> D7
    D1 --> D8
    D1 --> D9
    D1 --> D10
    D1 --> D11
    D1 --> D12
    D1 --> D13
    D1 --> D14
    D1 --> D15

    D2 --> E1
    D3 --> E1
    D4 --> E1
    D5 --> E1
    D6 --> E1
    D7 --> E1
    D8 --> E1
    D9 --> E1
    D10 --> E1
    D11 --> E1
    D12 --> E1
    D13 --> E1

    D6 <--> E2
    D7 <--> E2
    D8 <--> E2
    D14 <--> E2
    D15 <--> E2

    D14 <--> E3
    D15 <--> E3
    D11 <--> E4
    D10 <--> E4

    D14 <--> F1
    D14 <--> F2
    D14 <--> F3
    D14 <--> F4
    D15 <--> F5
```

---

## 7. Luồng nghiệp vụ cốt lõi

## 7.1. Happy path

```mermaid
sequenceDiagram
    participant Client as Client/Agency
    participant Portal as Client Portal
    participant API as ZeroTax API
    participant Ops as Sales/Ops
    participant Finance as Finance
    participant Invoice as Invoice Module
    participant Store as Document Storage
    participant Audit as Audit Log

    Client->>Portal: Xem booking và tạo invoice request
    Portal->>API: Submit invoice request + legal entity + attachments
    API->>Store: Lưu documents
    API->>Audit: Ghi log tạo request
    API->>Ops: Hiển thị request cho Ops/Finance
    Ops->>API: Kiểm tra dữ liệu booking/payment
    API->>Finance: Chuyển trạng thái chờ duyệt/xử lý
    Finance->>API: Approve request
    API->>Invoice: Tạo invoice
    Invoice->>Store: Lưu PDF/XML/reference
    Invoice->>Audit: Ghi log issue invoice
    API->>Portal: Cập nhật trạng thái completed
    Client->>Portal: Tải invoice
```

## 7.2. Risk path
Khi có mismatch giữa payer và invoice entity, hệ thống phải:

- chặn auto-issue
- yêu cầu upload thêm chứng từ
- chuyển qua approval flow
- ghi audit đầy đủ
- chỉ khi đủ điều kiện mới được issue invoice

---

## 8. Phân rã module backend

## 8.1. Auth Module
- login
- refresh token
- password reset
- session policy
- audit authentication events

## 8.2. Tenant & Organization Module
- tạo tenant
- tenant settings
- organization profile
- tax config
- brand config cơ bản

## 8.3. Identity & Access Module
- user
- role
- permission
- team scope
- tenant scoping

## 8.4. Customer & Legal Entity Module
- customer company
- payer
- legal entity
- tax profile
- validation status

## 8.5. Booking Module
- booking header
- booking items
- service dates
- booking status
- relationship tới customer / payer / agency

## 8.6. Payment Module
- payments
- allocations
- reconciliation status
- mismatch detection

## 8.7. Invoice Request Module
- request header
- request items
- supporting documents
- validation rules
- submit / resubmit / cancel

## 8.8. Approval Workflow Module
- workflow definition
- approval steps
- rule evaluation
- comments / rejection reasons

## 8.9. Invoice Module
- invoice header / items
- issue / cancel / replace / adjust
- external provider reference
- artifact storage link

## 8.10. Document Module
- upload/download
- metadata
- file version
- link to business object
- retention policy cơ bản

## 8.11. Reporting Module
- operational reports
- finance dashboard
- compliance dashboard

## 8.12. Audit Log Module
- immutable log pattern ở mức app
- entity timeline
- actor / action / before / after / source

## 8.13. Integration Module
- PMS connector
- ERP connector
- e-invoice connector
- payment connector
- retry / backoff / dead-letter handling đơn giản

---

## 9. Database design principles

### 9.1. Nguyên tắc
- Mỗi record business quan trọng phải có `tenant_id`.
- Các bảng trạng thái nên dùng enum rõ ràng.
- Dữ liệu workflow và audit phải tách khỏi dữ liệu nghiệp vụ chính.
- File không lưu trong DB; DB chỉ lưu metadata.
- Dùng soft delete cho entity business quan trọng nếu cần.
- Tạo index theo `tenant_id`, `status`, `created_at`, foreign keys.

### 9.2. Multi-tenancy
**Khuyến nghị:** shared database, shared schema, tenant_id per row.

Lý do:
- nhanh phát triển
- chi phí thấp
- dễ vận hành ở giai đoạn đầu

Khi scale lớn hơn, có thể chuyển sang:
- dedicated DB for enterprise tenants
- hoặc schema-per-tenant cho tenant rất lớn

---

## 10. Database Schema (logical)

```mermaid
erDiagram
    TENANTS ||--o{ ORGANIZATIONS : has
    TENANTS ||--o{ USERS : has
    TENANTS ||--o{ ROLES : has
    ROLES ||--o{ USER_ROLES : maps
    USERS ||--o{ USER_ROLES : assigned

    ORGANIZATIONS ||--o{ LEGAL_ENTITIES : owns
    ORGANIZATIONS ||--o{ CUSTOMERS : manages
    ORGANIZATIONS ||--o{ BOOKINGS : creates
    ORGANIZATIONS ||--o{ PAYMENTS : records
    ORGANIZATIONS ||--o{ INVOICE_REQUESTS : processes
    ORGANIZATIONS ||--o{ INVOICES : issues

    CUSTOMERS ||--o{ BOOKINGS : books
    LEGAL_ENTITIES ||--o{ INVOICE_REQUESTS : requested_for
    LEGAL_ENTITIES ||--o{ INVOICES : billed_to

    BOOKINGS ||--o{ BOOKING_ITEMS : contains
    BOOKINGS ||--o{ PAYMENT_ALLOCATIONS : receives
    BOOKINGS ||--o{ INVOICE_REQUESTS : source_for

    PAYMENTS ||--o{ PAYMENT_ALLOCATIONS : allocated_to

    INVOICE_REQUESTS ||--o{ INVOICE_REQUEST_ITEMS : contains
    INVOICE_REQUESTS ||--o{ APPROVAL_INSTANCES : routed_to
    INVOICE_REQUESTS ||--o{ ATTACHMENTS : supported_by
    INVOICE_REQUESTS ||--o| INVOICES : results_in

    INVOICES ||--o{ INVOICE_ITEMS : contains
    INVOICES ||--o{ ATTACHMENTS : has

    APPROVAL_FLOWS ||--o{ APPROVAL_STEPS : defines
    APPROVAL_INSTANCES ||--o{ APPROVAL_INSTANCE_STEPS : executes

    BOOKINGS ||--o{ AUDIT_LOGS : tracked_by
    PAYMENTS ||--o{ AUDIT_LOGS : tracked_by
    INVOICE_REQUESTS ||--o{ AUDIT_LOGS : tracked_by
    INVOICES ||--o{ AUDIT_LOGS : tracked_by

    TENANTS {
      uuid id PK
      text name
      text slug
      text status
      timestamptz created_at
    }

    ORGANIZATIONS {
      uuid id PK
      uuid tenant_id FK
      text name
      text tax_code
      text type
      timestamptz created_at
    }

    USERS {
      uuid id PK
      uuid tenant_id FK
      text email
      text full_name
      text status
      timestamptz created_at
    }

    ROLES {
      uuid id PK
      uuid tenant_id FK
      text code
      text name
    }

    USER_ROLES {
      uuid id PK
      uuid user_id FK
      uuid role_id FK
    }

    LEGAL_ENTITIES {
      uuid id PK
      uuid tenant_id FK
      uuid organization_id FK
      text company_name
      text tax_code
      text address
      text status
    }

    CUSTOMERS {
      uuid id PK
      uuid tenant_id FK
      uuid organization_id FK
      text company_name
      text tax_code
      text customer_type
      text status
    }

    BOOKINGS {
      uuid id PK
      uuid tenant_id FK
      uuid organization_id FK
      uuid customer_id FK
      text booking_code
      text service_type
      numeric total_amount
      text currency
      text status
      timestamptz booking_date
    }

    BOOKING_ITEMS {
      uuid id PK
      uuid booking_id FK
      text item_name
      int quantity
      numeric unit_price
      numeric line_total
    }

    PAYMENTS {
      uuid id PK
      uuid tenant_id FK
      uuid organization_id FK
      text payment_ref
      numeric amount
      text method
      text payer_name
      text payer_tax_code
      text status
      timestamptz paid_at
    }

    PAYMENT_ALLOCATIONS {
      uuid id PK
      uuid payment_id FK
      uuid booking_id FK
      numeric allocated_amount
    }

    INVOICE_REQUESTS {
      uuid id PK
      uuid tenant_id FK
      uuid organization_id FK
      uuid booking_id FK
      uuid legal_entity_id FK
      text request_no
      text status
      text risk_level
      text validation_result
      uuid created_by FK
      timestamptz submitted_at
    }

    INVOICE_REQUEST_ITEMS {
      uuid id PK
      uuid invoice_request_id FK
      text item_name
      int quantity
      numeric unit_price
      numeric line_total
    }

    APPROVAL_FLOWS {
      uuid id PK
      uuid tenant_id FK
      text name
      text trigger_type
      text status
    }

    APPROVAL_STEPS {
      uuid id PK
      uuid approval_flow_id FK
      int step_order
      text approver_type
      text rule_expression
    }

    APPROVAL_INSTANCES {
      uuid id PK
      uuid tenant_id FK
      uuid invoice_request_id FK
      uuid approval_flow_id FK
      text status
      timestamptz started_at
    }

    APPROVAL_INSTANCE_STEPS {
      uuid id PK
      uuid approval_instance_id FK
      int step_order
      uuid approver_user_id FK
      text status
      text comment
      timestamptz acted_at
    }

    INVOICES {
      uuid id PK
      uuid tenant_id FK
      uuid organization_id FK
      uuid invoice_request_id FK
      uuid legal_entity_id FK
      text invoice_no
      text invoice_type
      numeric total_amount
      text currency
      text status
      text external_ref
      timestamptz issued_at
    }

    INVOICE_ITEMS {
      uuid id PK
      uuid invoice_id FK
      text item_name
      int quantity
      numeric unit_price
      numeric line_total
    }

    ATTACHMENTS {
      uuid id PK
      uuid tenant_id FK
      text entity_type
      uuid entity_id
      text file_name
      text storage_key
      text mime_type
      bigint size_bytes
      text checksum
      text status
      timestamptz uploaded_at
    }

    AUDIT_LOGS {
      uuid id PK
      uuid tenant_id FK
      text entity_type
      uuid entity_id
      text action
      uuid actor_user_id FK
      jsonb before_data
      jsonb after_data
      jsonb metadata
      timestamptz created_at
    }
```

---

## 11. Bảng dữ liệu lõi nên có ngay từ đầu

### Nhóm quản trị
- tenants
- organizations
- users
- roles
- permissions
- user_roles

### Nhóm khách hàng / pháp nhân
- customers
- legal_entities
- contact_persons

### Nhóm booking / payment
- bookings
- booking_items
- payments
- payment_allocations

### Nhóm invoice workflow
- invoice_requests
- invoice_request_items
- approval_flows
- approval_steps
- approval_instances
- approval_instance_steps
- invoices
- invoice_items

### Nhóm chứng từ / kiểm soát
- attachments
- audit_logs
- integration_jobs
- notifications

---

## 12. Sitemap đề xuất

## 12.1. Admin / Internal Portal

```mermaid
flowchart TD
    A[Admin Portal]
    A --> A1[Login]
    A --> A2[Dashboard]
    A --> A3[Organizations]
    A --> A4[Legal Entities]
    A --> A5[Customers]
    A --> A6[Bookings]
    A --> A7[Payments]
    A --> A8[Invoice Requests]
    A --> A9[Approvals]
    A --> A10[Invoices]
    A --> A11[Documents]
    A --> A12[Reports]
    A --> A13[Users & Roles]
    A --> A14[Audit Logs]
    A --> A15[Integrations]
    A --> A16[Settings]

    A6 --> A61[Booking List]
    A6 --> A62[Booking Detail]
    A6 --> A63[Create/Edit Booking]

    A8 --> A81[Request List]
    A8 --> A82[Request Detail]
    A8 --> A83[Validation Result]

    A9 --> A91[Pending Approval]
    A9 --> A92[Approval History]

    A10 --> A101[Invoice List]
    A10 --> A102[Invoice Detail]
    A10 --> A103[Issue / Cancel / Replace]
```

## 12.2. Client / Agency Portal

```mermaid
flowchart TD
    B[Client Portal]
    B --> B1[Login]
    B --> B2[Dashboard]
    B --> B3[My Company Profile]
    B --> B4[My Bookings]
    B --> B5[Invoice Requests]
    B --> B6[Documents]
    B --> B7[Invoices]
    B --> B8[Support / Help]

    B4 --> B41[Booking List]
    B4 --> B42[Booking Detail]

    B5 --> B51[Create Request]
    B5 --> B52[Track Status]
    B5 --> B53[Resubmit Missing Docs]

    B7 --> B71[Invoice List]
    B7 --> B72[Invoice Detail / Download]
```

---

## 13. API design định hướng

### 13.1. API groups
- `/auth/*`
- `/me/*`
- `/admin/*`
- `/organizations/*`
- `/customers/*`
- `/legal-entities/*`
- `/bookings/*`
- `/payments/*`
- `/invoice-requests/*`
- `/approvals/*`
- `/invoices/*`
- `/documents/*`
- `/reports/*`
- `/audit-logs/*`
- `/integrations/*`

### 13.2. API principles
- mọi request phải có tenant context
- pagination cho list endpoints
- consistent error format
- idempotency cho action nhạy cảm nếu cần
- audit action ở service layer, không chỉ ở controller

---

## 14. Security và compliance baseline

### Bắt buộc nên có từ đầu
- RBAC + tenant isolation
- password hashing chuẩn
- access token ngắn hạn + refresh token
- audit log cho action quan trọng
- signed URL hoặc access-controlled download cho file
- validation dữ liệu thuế / hồ sơ đầu vào
- backup database + object storage
- environment secret management

### Nên có sớm sau MVP
- SSO / SAML cho enterprise
- IP allowlist cho admin backoffice
- field-level encryption cho dữ liệu nhạy cảm
- anomaly alert cho hành vi bất thường

---

## 15. Deployment architecture đề xuất

## 15.1. Environments
- **Local**: Docker Compose
- **Staging / Demo**: cloud environment riêng, data seed cố định
- **Production**: tách riêng DB, storage, secrets

## 15.2. Deployment layout

```mermaid
flowchart LR
    A[GitHub / GitLab] --> B[CI Pipeline]
    B --> C[Build Docker Images]
    C --> D[Container Registry]
    D --> E[Demo/Staging Deploy]
    D --> F[Production Deploy]

    E --> G[Web App]
    E --> H[API App]
    E --> I[Worker]
    E --> J[(PostgreSQL)]
    E --> K[(Redis)]
    E --> L[(Object Storage)]
```

## 15.3. Gợi ý CI/CD tối thiểu
- lint
- unit test smoke
- build frontend/backend
- migration check
- deploy staging tự động
- production deploy có manual approval

---

## 16. Logging, monitoring, operations

### Logging
- structured JSON log
- request id / correlation id
- actor / tenant / entity metadata

### Monitoring
- uptime checks
- API latency
- job failure rate
- storage usage
- invoice issuance success rate

### Alerts
- integration job thất bại liên tục
- queue backlog tăng cao
- DB connection lỗi
- file upload lỗi

---

## 17. Kiến trúc dữ liệu cho báo cáo

Giai đoạn đầu có thể dùng trực tiếp PostgreSQL để render dashboard đơn giản.

Khi số lượng dữ liệu tăng, có thể mở rộng theo hướng:

- read replica cho reporting
- materialized views
- warehouse riêng sau này

Nhưng chưa cần data warehouse ngay ở phase Early.

---

## 18. Lộ trình triển khai kỹ thuật theo phase

## Phase 0 – Investor Demo Ready
Mục tiêu: có flow đẹp, rõ, chạy ổn định.

Phạm vi:
- auth cơ bản
- dashboard
- booking list/detail
- payment list/detail
- invoice request create/detail
- upload document
- approval UI
- invoice detail/download mock hoặc semi-real
- audit timeline
- seeded demo data

## Phase 1 – MVP Internal Pilot
Mục tiêu: chạy thử với khách hàng thật hoặc tenant đầu tiên.

Bổ sung:
- RBAC chắc hơn
- validation rule thật hơn
- integration job framework
- report cơ bản
- production-grade logging/backups

## Phase 2 – Commercial MVP
Bổ sung:
- e-invoice integration thật
- payment reconciliation nâng cao
- notification center
- stronger audit/compliance controls
- self-service onboarding

---

## 19. Để làm bản demo web app cho nhà đầu tư ngay từ thời điểm Early, Dev cần chuẩn bị gì?

Đây là phần quan trọng nhất nếu mục tiêu là **gọi vốn / pitching**.

## 19.1. Tư duy đúng cho bản demo investor
Bản demo cho nhà đầu tư **không cần đầy đủ chức năng production**, nhưng bắt buộc phải cho thấy:

1. bài toán đủ lớn
2. giải pháp rõ ràng
3. workflow mượt
4. đội ngũ hiểu domain
5. kiến trúc có thể scale

Nhà đầu tư thường không cần thấy 100 màn hình; họ cần thấy:
- một use case thật
- một hành trình người dùng thuyết phục
- một sản phẩm có logic doanh nghiệp rõ ràng

## 19.2. Demo story nên chuẩn bị
Khuyến nghị dùng **1 câu chuyện xuyên suốt**:

**Booking tạo ra → khách yêu cầu hóa đơn → upload chứng từ → hệ thống phát hiện mismatch → cần phê duyệt → finance duyệt → hóa đơn được phát hành → toàn bộ audit trail hiển thị rõ**

Story này rất mạnh vì nó thể hiện đồng thời:
- pain point
- workflow
- compliance value
- product defensibility

## 19.3. Những gì Dev bắt buộc phải chuẩn bị

### A. Demo environment ổn định
- 1 môi trường demo riêng
- domain riêng hoặc subdomain đẹp
- dữ liệu seed cố định
- tài khoản login cố định theo role
- có script reset data nhanh
- loading nhanh, tránh bug bất ngờ

### B. Demo data chất lượng cao
Không dùng data rỗng hoặc data giả quá sơ sài.

Nên có sẵn:
- 3–5 organizations
- 10–20 bookings
- 5–10 payments
- 6–8 invoice requests
- 3 case hợp lệ
- 2 case mismatch
- 1 case bị reject
- 1 case đã issue invoice thành công
- bộ file chứng từ mẫu

### C. UI/UX phải “đủ enterprise”
Nhà đầu tư đánh giá rất nhanh qua cảm giác sản phẩm.

Cần ưu tiên polish cho các màn hình:
- dashboard
- booking detail
- invoice request detail
- approval screen
- invoice detail
- audit timeline

### D. Workflow thật, integration có thể giả
Khuyến nghị:
- làm **workflow thật**
- nhưng **mock** các tích hợp nặng như e-invoice provider, bank feed, PMS sync

Ví dụ:
- nút “Issue Invoice” vẫn hoạt động thật trong app
- nhưng provider response có thể mock
- file PDF có thể generate template demo

### E. Role-based accounts
Chuẩn bị ít nhất 4 account demo:
- admin
- sales/ops
- finance
- client/agency

Điều này giúp demo được multi-role workflow, rất thuyết phục.

### F. Demo script chi tiết
Dev + founder phải có script rõ:
- bắt đầu từ pain point
- show dashboard
- đi vào 1 booking cụ thể
- tạo invoice request
- show validation/risk
- approve
- issue invoice
- mở audit log
- kết thúc bằng khả năng scale/integration

### G. Fallback plan
Luôn chuẩn bị:
- video quay sẵn 2–3 phút
- screenshots của các bước chính
- account backup
- dataset backup
- nút reset hoặc script reset

---

## 19.4. Những thứ có thể fake ở giai đoạn demo
Có thể fake hoặc semi-fake:
- e-invoice provider callback
- bank sync real-time
- PMS sync tự động
- email queue production-grade
- analytics nâng cao

Nhưng không nên fake:
- logic nghiệp vụ cốt lõi
- role permissions cơ bản
- trạng thái workflow
- audit log
- document flow

---

## 19.5. Tech checklist cho đội Dev trước ngày demo

### Product / UX
- user journey hoàn chỉnh
- UI nhất quán
- dữ liệu realistic
- loading / empty / error states ổn

### Frontend
- auth ổn định
- không crash console
- responsive đủ dùng trên laptop
- form validation rõ ràng
- table/filter/search cơ bản

### Backend
- API ổn định
- seeded data script
- migrations rõ ràng
- audit logs hoạt động
- background jobs không treo

### Infra / Ops
- domain + SSL
- staging/demo environment riêng
- backup DB
- error logging
- health check
- monitoring đơn giản

### Demo Readiness
- demo script
- account phân vai
- sample documents
- sample invoices
- sample mismatch case
- script reset dữ liệu
- video backup

---

## 19.6. Bộ màn hình tối thiểu để thuyết phục nhà đầu tư

Khuyến nghị chỉ cần 8–10 màn hình tốt, không cần 40 màn hình trung bình.

1. Login
2. Executive Dashboard
3. Booking List
4. Booking Detail
5. Invoice Request Create
6. Invoice Request Detail + validation state
7. Approval Queue / Approval Detail
8. Invoice Detail / Download
9. Document Viewer / Attachment List
10. Audit Timeline

---

## 19.7. Team tối thiểu để dựng bản demo nhanh
Nếu làm lean, tối thiểu nên có:

- **1 Product-minded Founder / PM**: chốt use case, demo story
- **1 Full-stack Engineer**: làm flow chính end-to-end
- **1 Frontend/UI Engineer hoặc strong product designer**: polish UI
- **1 part-time QA / operator**: kiểm tra demo script, seed data, edge cases

Nếu team rất nhỏ, 1 full-stack giỏi vẫn có thể làm, nhưng cần ưu tiên đúng scope.

---

## 20. Scope khuyến nghị cho bản demo đầu tiên

### Nên làm thật
- login
- tenant/org context
- booking data
- payment data
- invoice request form
- file upload
- approval state machine
- invoice record
- audit trail

### Nên mock
- PMS import tự động
- e-invoice provider thực
- payment gateway live
- advanced reporting
- full notification engine

---

## 21. Rủi ro nếu làm sai hướng ở giai đoạn Early

### 1. Làm quá nhiều integration quá sớm
Hệ quả: chậm, dễ vỡ demo, team mệt.

### 2. UI đẹp nhưng workflow rỗng
Hệ quả: investor thấy “chỉ là dashboard đẹp”.

### 3. Code microservices quá sớm
Hệ quả: mất tốc độ, khó maintain.

### 4. Không chuẩn bị seeded data tốt
Hệ quả: demo thiếu thuyết phục.

### 5. Không có audit/compliance narrative
Hệ quả: mất lợi thế khác biệt của ZeroTax.

---

## 22. Khuyến nghị cuối cùng

Nếu mục tiêu hiện tại là **ra bản demo sớm để trình bày với nhà đầu tư**, hướng hợp lý nhất là:

- **Next.js + NestJS modular monolith**
- **PostgreSQL + Redis + S3/MinIO**
- **2 portal**: internal admin + client portal
- tập trung vào **1 demo flow cực mạnh** thay vì quá nhiều tính năng rời rạc
- chuẩn bị **seed data, demo script, audit trail, approval flow** thật chỉn chu

Điều thuyết phục nhà đầu tư không phải là số lượng màn hình, mà là việc ZeroTax cho thấy:

- hiểu pain point sâu
- có workflow chuẩn doanh nghiệp
- có khả năng trở thành hạ tầng compliance / invoicing layer cho ngành

---

## 23. Deliverables khuyến nghị sau tài liệu này

Sau tài liệu kiến trúc này, đội Dev / founder nên làm tiếp theo đúng thứ tự:

1. **Product demo flow spec** (1 use case chính)
2. **Wireframe 8–10 màn hình cốt lõi**
3. **ERD vật lý chi tiết hơn**
4. **API contract cho các module chính**
5. **Seed demo dataset**
6. **Sprint plan 2–4 tuần cho investor demo**
7. **Investor-facing architecture slide 1 trang**

---

## 24. Kết luận ngắn

ZeroTax nên bắt đầu bằng một kiến trúc **lean nhưng có chiều sâu nghiệp vụ**:

- đủ nhanh để ra demo
- đủ đúng để chứng minh năng lực sản phẩm
- đủ chắc để chuyển hóa thành MVP

Đó là điểm cân bằng tốt nhất giữa **speed**, **credibility** và **scalability** ở giai đoạn Early.
