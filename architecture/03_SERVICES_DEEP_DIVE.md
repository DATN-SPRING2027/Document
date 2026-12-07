# Continuum AI — Chi Tiết Các Domain Services (Services Deep-Dive)

> Nằm trong tài liệu kiến trúc tổng thể Continuum AI. Xem [Mục lục](README.md).

---

## 1. Tổng quan phân rã Domain Services

Kiến trúc backend của Continuum AI có **9 Bounded Services** (8 dịch vụ NestJS/TypeScript và 1 AI Engine FastAPI/Python). Task đã là một bounded context trong danh sách này; quyết định mới tách nó thành process/container NestJS độc lập nhưng giữ source code trong repository DATN_BE hiện tại.

Mỗi dịch vụ tuân thủ nguyên tắc **Đơn trách nhiệm (Single Responsibility Principle - SRP)** và được tổ chức theo cấu trúc Clean Architecture 4 tầng.

---

## 2. Chi tiết 9 Bounded Services

### 2.1. `svc_iam` (Authentication, Session & Identity Governance)
* **Thư mục:** `backend/src/modules/auth/` và `backend/src/modules/identity/`
* **Trách nhiệm:** 
  - Xác thực User và quản lý tài khoản/session theo contract được duyệt; luồng invite/onboarding thành viên còn chờ chốt.
  - Cấp phát Access Token (JWT có Scoped Claims: `userId`, `orgId`, `roles`, `projectIds`) và Refresh Token.
  - Quản lý phiên an toàn (`refresh_sessions`) với cơ chế **Refresh Token Rotation & Reuse Detection**.
  - Quản lý ba role Organization/Project: `ADMIN`, `TEAM_LEADER`, `MEMBER`; `PLATFORM_OPERATOR` là actor vận hành nền tảng riêng, không phải Organization role.
  - Xác thực Organization Context từ `OrganizationMembership`; chỉ trạng thái `ACTIVE` tạo context. RoleAssignment không thay thế membership.
  - Project create yêu cầu user đã xác thực, context tin cậy khớp Organization và membership `ACTIVE`; không yêu cầu role hay grant `project.create`. Project mới là `PRIVATE`, creator được bootstrap thành Project `MEMBER`.
  - Có thể còn lưu collection `organization_capability_grants` theo schema hiện tại, nhưng `project.create` không được dùng làm cổng tạo Project.
* **Collections sở hữu (target contract cần đối chiếu implementation):** `users`, `organizations`, `organization_memberships`, `projects`, `teams`, `project_memberships`, `team_memberships`, `roles`, `role_assignments`, `organization_capability_grants`, `refresh_sessions`.
* **API Endpoints chính:**
  - `POST /api/v1/auth/login`: Xác thực và cấp token.
  - `POST /api/v1/auth/refresh`: Đổi token mới, hủy token cũ trong `refresh_sessions`.
  - `POST /api/v1/auth/logout`: Đưa `jti` vào Redis Blacklist (<1ms).
  - `POST /api/v1/iam/projects/:id/members`: Thêm thành viên vào dự án.
  - Project-create endpoint phải enforce active Organization Membership và matching trusted context; không gắn `@RequireCapability('project.create')` vào luồng này. Cụ thể API path/payload tiếp tục theo IAM OpenAPI.

---

### 2.2. `svc_capture` (Daily Knowledge Capture & Worklogs)
* **Vị trí source hiện tại:** `DATN_BE/src/services/capture/` và gateway `DATN_BE/src/gateway/`.
* **Trách nhiệm:**
  - Lưu Task Note có cấu trúc `title`, `accomplishments`, `approach`, `reason` (và canonical Markdown v2) gắn với một Task tồn tại; Task Note được xác nhận khi tạo và không cần Leader duyệt.
  - Quản lý Project Document với version bất biến và trạng thái `DRAFT`, `PENDING_REVIEW`, `APPROVED`, `CHANGES_REQUESTED`, `REJECTED`, `ARCHIVED`.
  - Tạo kỳ Periodic Work Report (cả scope `MEMBER` và `LEADER`) cho thành viên đang active; cấu hình tần suất theo lịch dự án.
  - Cung cấp trợ lý **Evidence-Grounded Periodic Work Report AI**:
    - Auto-Draft từ bằng chứng Task (`svc_task` read-only contract) và `CONFIRMED` Task Notes qua `WorkNoteLlmSecurityGateway`.
    - Async Drift & Contradiction Verification bất đồng bộ có retry khi submit báo cáo (tách biệt độ trễ lấy bằng chứng khỏi phản hồi submit, gắn chặt kết quả theo `reportVersion` + `verificationId`, phân biệt trạng thái lỗi `EVIDENCE_UNAVAILABLE` / `FAILED` / `BLOCKED_SENSITIVE_DATA`).
    - Period Pulse & Leader Draft Seed cho `Leader`/`Manager` với tỷ lệ nộp tổng hợp toàn kỳ trong MongoDB và gom cụm điểm nghẽn theo vector embedding.
  - Xác thực quyền từ IAM API và Task API theo phiên người dùng, Organization và Project scope; dùng chung quy tắc đọc báo cáo giữa `WorkNotesService` và `WorkReportAiService` (Leader chỉ đọc báo cáo `LEADER` của chính mình). Không dùng FE permission làm hàng rào bảo mật.
  - Chỉ phát integration event cho nguồn đã được duyệt; khi đồng bộ `WORK_REPORT` đã `APPROVED` sang SAG, chỉ gắn `ATTACHED_TO_TASK` từ kết quả kiểm chứng `COMPLETED` của đúng `reportVersion` đã duyệt, kèm luồng `KNOWLEDGE_SOURCE_REPLACED` (`AI_VERIFICATION_TASK_LINKS_ENRICHED`) idempotent nếu kiểm chứng hoàn tất sau thời điểm duyệt. Task Note không tự động trở thành tri thức chính thức.
* **Collections sở hữu (`continuum_capture`):** `work_notes`, `work_note_versions`, `project_documents`, `project_document_versions`, `work_reports` (gồm `provenance.aiVerification`), `work_report_versions`, `work_report_ai_verifications` (kèm 2 additive indexes `work_report_ai_verifications_report_latest`, `work_report_ai_verifications_report_version`), `work_report_settings`; integration event dùng Capture `outbox_events` hiện có.
* **Triển khai tách service, lưu giữ dữ liệu & rollback:**
  - Trong triển khai tách microservice (`docker-compose.microservices.yml` và Helm `charts/continuum-ai/templates/domain-services.yaml`), `svc_capture` được cấp `IAM_SERVICE_URL` và `TASK_SERVICE_URL` để gọi nội bộ `/internal/tasks/projects/:projectId/work-report-evidence`; khi thiếu cấu hình hoặc Task API lỗi, kiểm chứng trả trạng thái `EVIDENCE_UNAVAILABLE` riêng thay vì chấm từ snapshot rỗng.
  - Triển khai index cộng thêm, lưu giữ dữ liệu kiểm chứng theo phiên bản và rollback ứng dụng tương thích ngược xem chi tiết tại [`database-design/02_SVC_CAPTURE_SCHEMA.md`](../database-design/02_SVC_CAPTURE_SCHEMA.md).
* **API Endpoints chính:**
  - `GET|POST /api/v1/capture/projects/:projectId/tasks/:taskId/notes`, `GET|PATCH|DELETE .../notes/:noteId`, cùng `GET /api/v1/capture/projects/:projectId/work-notes` và `GET .../work-notes/:noteId`.
  - `GET|POST /api/v1/capture/projects/:projectId/documents`, `GET|PATCH .../documents/:documentId`, `PUT|GET .../documents/:documentId/file`, cùng `submit`, `approve`, `request-changes`, `reject`, `archive`.
  - `GET|PATCH /api/v1/capture/projects/:projectId/work-report-settings`.
  - `GET|POST /api/v1/capture/projects/:projectId/work-reports`, `GET|PATCH .../work-reports/:reportId`, cùng `submit`, `approve`, `request-changes`, `reject`.
  - `POST /api/v1/capture/projects/:projectId/work-reports/:reportId/ai/auto-draft`, `GET /api/v1/capture/projects/:projectId/work-reports/:reportId/ai/verification`, `POST .../ai/verification/run`, `GET|POST /api/v1/capture/projects/:projectId/work-reports/ai/period-pulse(/refresh)`.
  - Hợp đồng OpenAPI: `DATN_BE/docs/openapi/work-note-v1.openapi.yaml`.

---

### 2.3. `svc_task` (Continuum-owned task lifecycle)
* **Vị trí:** Microservice NestJS độc lập, source tại `DATN_BE/src/services/task/`; chạy bằng entrypoint riêng trong deployment hiện có. Không tạo repository ManageWork mới. Chi tiết quyết định xem [ADR-010](../research-tech/ADR-010-task-service-in-existing-repositories.md).
* **Trách nhiệm:**
  - Xử lý create/list/detail/update/assignment/status/basic search-filter trong phạm vi quyền đã duyệt.
  - Lưu bản ghi task chuẩn trong MongoDB; API là đường đọc/ghi duy nhất cho task lifecycle.
  - Kiểm tra organization/project/team scope và quyền trên từng thao tác; đề xuất mỗi task thuộc một project và tối đa một team.
  - Ghi `task_events` append-only cùng mutation task bằng MongoDB transaction; task events không thay thế compliance audit.
  - Xác thực Task thuộc đúng Project/Organization khi Task Note gắn với `taskId` bắt buộc.
* **Database sở hữu:** `continuum_task` trên MongoDB replica set hiện có; chỉ Task service đọc/ghi collections của mình. Không tạo MongoDB cluster vật lý mới.
* **Giao tiếp:** CRUD, tìm kiếm và assignment là internal HTTP API qua Gateway/service contract; Agent và các service khác không gọi Mongo trực tiếp. Dùng Redis transport/BullMQ đã có cho event hoặc công việc nền cần thiết, không thay HTTP command bằng event bất đồng bộ.
* **Triển khai:** Dùng chung build/image của DATN_BE, riêng process, port nội bộ, env, health/readiness, logs và resource configuration. Port `3009` cùng `TASK_SERVICE_URL` là đề xuất chờ chốt trong implementation, chưa phải cấu hình hiện tại.
* **API contract:** Route/DTO chính thức chốt sau khi duyệt Use Case; không có Jira webhook/import/sync trong MVP. Chi tiết field/status proposal xem [Task management persistence design](../database-design/12_TASK_MANAGEMENT_SCHEMA.md).

---

### 2.4. `svc_lifecycle` (Verification Inbox & Knowledge Lifecycle)
* **Thư mục:** `backend/src/modules/knowledge/`
* **Trách nhiệm:**
  - Cung cấp Hộp thư kiểm chứng (**Verification Inbox**) cho SME và Team Leader theo đúng domain được phân công.
  - Quản lý máy trạng thái vòng đời tri thức:
    $$\text{PROPOSED} \longrightarrow \text{UNDER\_REVIEW} \longrightarrow \text{VERIFIED / ACTIVE} \longrightarrow \text{SUPERSEDED / DEPRECATED}$$
  - **Giao dịch ACID Đa tài liệu:** Khi phê duyệt, tạo một `knowledge_versions` mới, cập nhật version cũ thành `SUPERSEDED`, ghi nhận `knowledge_evidence` và log `knowledge_verifications` trong cùng 1 Mongoose Transaction.
  - Định kỳ quét các module quá hạn review (`cadenceDays`) để sinh ra `knowledge_gaps`.
* **Collections sở hữu:** `knowledge_objects`, `knowledge_proposals`, `knowledge_versions`, `knowledge_evidence`, `knowledge_verifications`, `knowledge_gaps`, `knowledge_conflicts`.
* **API Endpoints chính:**
  - `GET /api/v1/lifecycle/inbox`: Lấy danh sách tri thức chờ duyệt theo scope của user.
  - `POST /api/v1/lifecycle/proposals/:id/verify`: Phê duyệt hoặc từ chối tri thức đề xuất.
  - `GET /api/v1/lifecycle/gaps`: Xem danh sách khoảng trống tri thức.

---

### 2.5. `svc_chat` (Cited Assistant & RAG Engine)
* **Thư mục:** `backend/src/modules/chat/`
* **Trách nhiệm:**
  - Xử lý câu hỏi của người dùng, phân tích ý định (Query Planning).
  - **Pre-Retrieval Scoped ACL:** Tính toán tập quyền hiệu lực $P_{\text{eff}}$ và gửi kèm truy vấn sang FastAPI SAG Engine để giới hạn không gian tìm kiếm.
  - **Trích dẫn minh bạch (Citation Grounding):** Ráp nối các đoạn trích từ vector store với `knowledge_evidence` trong MongoDB để hiển thị nguồn gốc câu trả lời.
  - **Chống ảo giác (No Hallucination):** Nếu điểm tương đồng thấp hoặc thiếu bằng chứng, trả về `INSUFFICIENT_EVIDENCE` và hỗ trợ 1-click tạo `knowledge_gaps`.
* **Collections sở hữu:** `chat_sessions`, `chat_messages`, `query_logs`, `retrieval_logs`.
* **API Endpoints chính:**
  - `POST /api/v1/chat/sessions`: Khởi tạo phiên trò chuyện.
  - `POST /api/v1/chat/sessions/:id/messages`: Gửi câu hỏi, stream câu trả lời qua SSE.
  - `POST /api/v1/chat/sessions/:id/report-gap`: Báo cáo khoảng trống tri thức từ câu hỏi chưa trả lời được.

---

### 2.6. `svc_handover` (Handover & Audio Continuity Service)
* **Thư mục:** `backend/src/modules/handover/`
* **Trách nhiệm:**
  - Khởi tạo quy trình bàn giao khi một thành viên hoặc Team Leader rời dự án / đổi nhóm.
  - Tìm task chưa kết thúc (`TODO`, `IN_PROGRESS`, `BLOCKED`) qua Task API theo project/team/người phụ trách; Team Leader chọn task cho gói bàn giao.
  - Lệnh giao task gọi Task API để chuyển assignee canonical sang successor; Handover lưu `taskId`, recipient và trạng thái tiếp nhận riêng. Successor không kế thừa quyền đọc toàn project.
  - Gọi Task service qua contract nội bộ; `operationId` chống lặp cho giao owner. Không đọc/ghi trực tiếp database `continuum_task`.
  - Do Task và Handover sở hữu persistence riêng, thao tác dùng `operationId` idempotent cùng retry/compensation; Handover không ghi trực tiếp collection `tasks`.
  - **Host phiên phỏng vấn Audio:** Mở kết nối WebSocket tại `/ws/handover`, nhận luồng âm thanh từ microphone client, đẩy lên Cloudflare R2 và đưa vào `handover-queue` để gọi Whisper API trích xuất transcript.
  - Tự động tổng hợp lộ trình học việc (**Successor Learning Path**) cho nhân sự mới.
* **Collections sở hữu:** `handovers`, `handover_items`, `handover_assignments`, `responsibilities`, `responsibility_assignments`, `interviews`, `interview_sessions`, `learning_paths`.
* **API Endpoints chính:**
  - `POST /api/v1/handovers/initiate`: Khởi tạo bàn giao trách nhiệm.
  - `GET /api/v1/handovers/:id/package`: Lấy gói tài liệu và checklist bàn giao.
  - `PUT /api/v1/handovers/:id/items/:itemId/signoff`: Leader/SME xác nhận hoàn thành mục bàn giao.
  - `WS /ws/handover`: Kênh WebSocket nhận audio stream phỏng vấn.

---

### 2.7. `svc_ingestion` (Ingestion Coordinator Service)
* **Thư mục:** `backend/src/modules/storage/` và `backend/src/modules/ingestion/`
* **Trách nhiệm:**
  - Tiếp nhận yêu cầu upload tài liệu (PDF, DOCX, Markdown, TXT, Ảnh).
  - Cấp **Presigned PUT URL** để Client tải trực tiếp file lên Cloudflare R2 (không qua backend để bảo toàn CPU).
  - Xác thực mã băm SHA-256 của file để chống upload trùng lặp.
  - Trước khi index, chỉ gửi author-confirmed Work Note/evidence đã qua kiểm tra quyền và policy nguồn của Continuum; task record, title/description/status/assignee không phải nguồn SAG độc lập.
  - Tạo bản ghi trong `ingestion_jobs` và đẩy job vào BullMQ `ingestion-queue` để kích hoạt worker phân tách tài liệu.
  - Lưu trữ ánh xạ chunk vector vào `sag_mappings`.
* **Collections sở hữu:** `sources`, `source_acls`, `documents`, `document_versions`, `ingestion_jobs`, `sag_mappings`.
* **API Endpoints chính:**
  - `POST /api/v1/ingestion/presign`: Lấy URL tải trực tiếp lên Cloudflare R2.
  - `POST /api/v1/ingestion/complete`: Thông báo upload xong để xếp hàng bóc tách.
  - `GET /api/v1/ingestion/jobs/:id/status`: Kiểm tra tiến độ OCR và Indexing.

---

### 2.8. `svc_notification` (Notification & Mail Service)
* **Thư mục:** `backend/src/modules/notifications/`
* **Trách nhiệm:**
  - Là người tiêu thụ (Consumer/Worker) của hàng đợi BullMQ `mail-queue`.
  - Kết nối với nhà cung cấp email đám mây (`edge_mail` - SMTP / Resend / SendGrid) để gửi email giao dịch: Kích hoạt tài khoản, OTP Reset Password.
  - **Cronjob nhắc nhở lúc 17:30:** Gửi email cho các dev chưa xác nhận Daily Note trong ngày.
  - Gửi email cảnh báo tức thời cho SME khi có tri thức mới xuất hiện trong Verification Inbox.
  - Bắn thông báo In-App thời gian thực qua Redis Pub/Sub đến Client qua WebSocket.
* **Hàng đợi liên kết:** BullMQ `mail-queue`, Redis Pub/Sub channel `user:notify:{userId}`.
* **API Endpoints chính:**
  - `GET /api/v1/notifications`: Lấy danh sách thông báo chưa đọc.
  - `PUT /api/v1/notifications/:id/read`: Đánh dấu đã xem thông báo.

---

### 2.9. `svc_ai_engine` (SAG AI Engine - FastAPI / Python)
* **Thư mục:** `ai-service/app/`
* **Trách nhiệm:**
  - **Bộ định tuyến OCR kép:**
    * File văn bản chuẩn (PDF text, DOCX, MD): Xử lý bằng **MarkItDown** để giữ cấu trúc bảng biểu và header.
    * File scan hoặc ảnh chụp: Định tuyến qua **MinerU OCR** để bóc tách chữ và công thức.
  - **Chunking & Embedding:** Chia văn bản theo Markdown headers (kích thước 512 tokens, overlap 10%), sinh vector nhúng.
  - **Vector Store target:** Thiết kế MVP dùng **LanceDB** cục bộ với chỉ mục disk-backed IVF-PQ / HNSW; đây là target được chấp nhận, không chứng minh runtime hiện tại đã tích hợp (cần xác minh source/deployment).
  - **Hybrid Search & Reranker:** Kết hợp tìm kiếm từ khóa (BM25) và tìm kiếm ngữ nghĩa vector theo bộ lọc Scoped ACL.
  - **LLM Gateway:** Tích hợp đa mô hình (Gemini 2.5 Flash/Pro, Whisper API, OpenAI fallback).
* **API Endpoints nội bộ (mTLS / Internal HTTP):**
  - `POST /api/v1/sag/parse-and-index`: API mục tiêu bóc tách file từ R2 và lập chỉ mục qua SAG/LanceDB adapter.
  - `POST /api/v1/sag/hybrid-search`: Tìm kiếm đoạn trích kèm Scoped ACL filter.
  - `POST /api/v1/sag/llm/generate-proposal`: Trích xuất đề xuất tri thức từ evidence.
  - `POST /api/v1/sag/audio/transcribe`: Chuyển giọng nói phỏng vấn thành văn bản qua Whisper.
