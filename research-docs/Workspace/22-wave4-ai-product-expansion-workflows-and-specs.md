# 22 · Wave 4 — AI Product Expansion: Kiến trúc Triển khai, Quy trình Nghiệp vụ, Cấu hình & Giới hạn Nghiên cứu

> **Loại tài liệu:** Đặc tả kỹ thuật & nghiệp vụ không đóng băng (Non-Frozen Specification — tiếp nối `20-wave3-...` và `21-wave35-...`, giữ nguyên vùng số `17`–`19` cho bộ tài liệu Handover v1)  
> **Ngày cập nhật:** `2026-12-16`  
> **Nhánh đồng bộ:** `docs/Thang-wave4-ai-product-expansion` (khởi tạo từ `Document@41890d0`, PR #76)  
> **Baseline mã nguồn Wave 4:** `sag-laya-integration@ea56fee` (PR #104) · `DATN_BE@1646d80` (PR #181) · `DATN_FE@01ab59d` (PR #190) · `Dataset@8946255` (PR #23) · `Document@41890d0` (PR #76)  
> **Tuân thủ đóng băng cốt lõi:** Tuân thủ tuyệt đối [`Document/.agents/rules/strict-core-specs-freeze.md`](../../.agents/rules/strict-core-specs-freeze.md) §2 — **KHÔNG chỉnh sửa** bất kỳ tệp nào thuộc `architecture/`, `database-design/`, `deploy/`. Toàn bộ đề xuất cập nhật tài liệu đóng băng được tách riêng tại [`23-wave4-frozen-spec-errata-proposals.md`](./23-wave4-frozen-spec-errata-proposals.md) ở trạng thái chờ chủ dự án phê duyệt tường minh.  
> **Hợp đồng máy đọc OpenAPI 3.1.0:** [`contracts/wave4-ai-product-v1.openapi.yaml`](./contracts/wave4-ai-product-v1.openapi.yaml)

---

## 1. Phạm vi Wave 4 & Nguyên tắc Bất biến Miền Nghiệp vụ

Wave 4 mở rộng nền tảng Continuum AI từ lớp hạ tầng truy xuất & bảo mật (Wave 3 / Wave 3.5) thành **5 năng lực AI sản phẩm tích hợp sâu** dùng chung một nền tảng an toàn:

1. **G06 — Knowledge Search (Tìm kiếm tri thức):** Tìm kiếm ngữ nghĩa & hybrid trên tri thức dự án đủ điều kiện với **0 lệnh gọi LLM sinh văn bản**.
2. **G12 — Contextual Task AI Assistant (Trợ lý công việc):** Trợ lý chỉ đọc trong Chi tiết công việc, tách bạch hoàn toàn dữ kiện vận hành MongoDB với tri thức đã duyệt từ SAG.
3. **G09 — Intelligent Knowledge Gap Detection (Khoảng trống tri thức):** Bộ quy tắc xác định phát hiện khoảng trống tri thức (chạy không cần LLM) tách biệt với hồ sơ DATN-413 do con người chủ động gửi/đóng.
4. **G13 — Capture Assistants (Trợ lý ghi nhận):** Gồm cả **G13a Work Note Assistant** (hỗ trợ cả biểu mẫu v1 và markdown v2) và **G13b Periodic Work Report Assistant**, nghiêm cấm bịa đặt và bắt buộc con người xem trước/áp dụng có chọn lọc/tự lưu.
5. **G10 — AI Handover Copilot (Trợ lý bàn giao):** Trợ lý gắn chặt với phiên bản xuất bản (`revisionId`) và phiên bản phân công (`assignmentVersion`, `successorUserId`), tái sử dụng G09 làm nguồn sự thật duy nhất và bảo toàn 100% máy trạng thái Handover v1/v2.

### 1.1 Bất biến không thỏa hiệp (Non-Negotiable Domain Invariants)
- **Tách biệt vai trò & nhãn hiển thị (`02_ACTORS_ROLES_AND_PERMISSIONS.md`):**
  - `PLATFORM_OPERATOR` (FE: **Admin**) · Org `ADMIN` (`projectId: null`, FE: **Manager**) · Project `TEAM_LEADER`/`LEADER` (FE: **Leader**) · `MEMBER` (FE: **Member**).
  - **Trap 5 (Quyết định `OD-G09-02`, `OD-G12-01`, `OD-G10-03`):** Organization Manager (`ADMIN`) **không là thành viên ACTIVE** của Project không có quyền truy cập các bề mặt AI dự án (`404 PROJECT_NOT_FOUND`).
  - `A` (Departing), `B` (Successor), `D` (Coordinator) là **trách nhiệm gắn theo từng bản ghi Handover**, không phải vai trò toàn cục.
- **Điều kiện tri thức cứng (Wave 3.5 `W35-01`, `DEC-W4-D04`):**
  - Chỉ `PROJECT_DOCUMENT` (Tier 2) và `WORK_REPORT` (Tier 3) ở trạng thái `APPROVED` và chưa bị thu hồi mới có `knowledge_eligible = true`.
  - Toàn bộ `WORK_NOTE` / `TASK_NOTE` (Tier 4) luôn giữ `knowledge_eligible = false` kể cả sau khi được duyệt — không xuất hiện trong G06, G12 citations, G13 reference suggestions hay G10 reading plan.
- **Tách biệt 4 lớp nguồn gốc dữ liệu (`AiProvenance`):**
  - `OPERATIONAL_FACT`: dữ kiện vận hành trực tiếp từ MongoDB (trạng thái Task, người phụ trách, hạn, tiến độ Handover…), trả xác định từ BE và **không bao giờ gắn trích dẫn SAG**.
  - `VERIFIED_KNOWLEDGE`: tri thức đủ điều kiện đã duyệt từ SAG kèm `documentVersionId` & `versionNo` đã đối khớp.
  - `USER_PROVIDED` / `UNREVIEWED_CONTENT`: văn bản người dùng soạn thảo hoặc ghi chú chưa được phân loại là tri thức đã phê duyệt.
- **Thẩm quyền quyết định thuộc con người:** AI **không bao giờ** tự động phê duyệt, xuất bản Handover revision, chấp nhận Handover, chuyển giao Task, hoàn tất/hủy Handover, thay đổi thành viên/ACL, offboarding, tự lưu/gửi Work Note/Work Report, hay tự tạo/đóng hồ sơ `knowledge_gaps` DATN-413. Mọi câu lệnh yêu cầu hành động cấm bị chặn xác định trên BE (`ACTION_NOT_PERMITTED_FOR_AI`, `0` lệnh gọi LLM, `0` ghi DB).

---

## 2. Kiến trúc Nền tảng AI Dùng Chung (Shared AI Foundation)

Toàn bộ 5 tính năng dùng chung một chuỗi kiểm soát thống nhất, không dựng RAG pipeline hay vector DB thứ hai:

```text
FE Product Surface (Next.js App Router, BFF /api/backend, runtime GET .../ai-features)
  -> BE Monolith / Gateway Allowlist (Cookie/Bearer + X-CSRF-Token + Cache-Control: no-store)
  -> AiFeatureFlagsService (default false -> 404 AI_FEATURE_DISABLED)
  -> AiContextResolver (server-resolved ACTIVE org + ACTIVE project membership)
  -> Feature Object AuthZ & Deterministic Operational Reads (MongoDB)
  -> AiEvidenceService (SAG POST /api/v1/search answer_mode="none"|"grounded" + BE fail-closed re-authz)
  -> 3 Approved Generation Paths ONLY (P1 SAG Search | P2 SAG Handover Assist | P3 BE Capture Providers)
  -> Verification (documentVersionId+sagDocumentId citation intersection, Revocation Guard, classifyForbiddenAiAction)
  -> AiObservabilityService (safe allowlisted metadata only; zero prompts/snippets/secrets)
```

### 2.1 Thành phần cốt lõi đã triển khai
- **Backend (`DATN_BE` — `src/integrations/ai-engine/shared-ai/**`, `src/common/redis/{principal-revocation.service,redis-error.util}.ts`, `ai-chat.service.ts`, `ai-engine-auth.controller.ts`, `ai-engine.module.ts`):**
  - `AiFeatureFlagsService` & `AiFeaturesController` (`GET /api/v1/ai-chat/projects/:projectId/ai-features` — khám phá cờ runtime trên BE, không dùng `NEXT_PUBLIC_AI_*`).
  - `AiContextResolver`: giải quyết principal/org/project phía server (cấm `projectId="all"`, dự án `ARCHIVED`, lệch `X-Organization-Id`, Manager ngoài dự án).
  - `AiEvidenceService`: `retrieve()` (bắt buộc `stats.answer_mode === 'none' && generation_calls === 0`, tách batch theo `(sagDocumentId, versionNo)` chống ghi đè đa phiên bản) và `groundedAnswer()` (giao cắt trích dẫn bắt buộc đối khớp cặp `(documentVersionId, sagDocumentId)` trên tập `allAuthorized` trước khi cắt hiển thị `topK`, xóa sạch `answer`/`citations`/`evidence` khi bị thu hồi); `HttpAiEngineClient` truyền caller `AbortSignal` hủy tức thì upstream.
  - **Priority 0 Thu hồi trực tiếp SAG JWT (`TB4`, `0 giây`) & `H-05` (`503 REDIS_UNAVAILABLE`):** `PrincipalRevocationService` tăng đồng bộ hậu-commit các monotonic epoch trên cụm Redis dùng chung dưới namespace chuẩn **`continuum:sag:principal_rev`** (`user`, `org:user`, `project:user`, `project`) trên toàn bộ đường IAM (gồm xóa/đình chỉ thành viên/tài khoản, lưu trữ/xóa dự án, đăng xuất cả đường refresh-cookie-only, `PasswordResetService.completeReset`, phát hiện trộm replay `REPLAYED`, chuyển tổ chức); `POST /api/v1/ai-engine/auth/sag-exchange` không lưu JWT thô trong Redis mà tái xác thực trực tiếp 5 collection MongoDB + Redis blacklist qua `SagPrincipalVerificationService`; `redis-error.util.ts` + `StructuredExceptionFilter` ánh xạ lỗi kết nối/timeout Redis sang **`HTTP 503 REDIS_UNAVAILABLE`** (`Retry-After: 1`, `Cache-Control: no-store`, tuyệt đối không fail-open).
  - `readAiRequestHeaders` / `readAiMutationHeaders` (ép CSRF cho mọi cookie-auth POST/PUT/PATCH/DELETE), `classifyForbiddenAiAction` (EN/VI), `aiCacheKey` (SHA-256 theo principal + org + project + context + revision + assignmentVersion), `AiObservabilityService`.
- **AI Engine (`sag-laya-integration` — `SAG/apps/api/sag_api/{schemas/search.py, services/retrieval_service.py, services/search_only_calibration.py, services/query_embedding_coalescer.py, services/revocation_guard.py, core/security.py, core/principal_assertion.py, core/deps.py, api/v1/search.py}`):**
  - Thêm `answer_mode: "grounded" | "none"` (mặc định `"grounded"`, tương thích ngược hoàn toàn) trên `POST /api/v1/search`.
  - Khi `answer_mode == "none"`: truyền `llm=None` (0 lệnh gọi LLM), bỏ qua `synthesize_search_answer`, tự đủ an toàn cho cả lời gọi trực tiếp bằng SAG JWT (pre-ANN ACL + `knowledge_eligible=true` + version gate + `filter_live_authorized_sections` fail-closed tái sử dụng `AsyncSession`), bỏ qua `save_exploration`, chạy hiệu chuẩn hậu-ACL **`search_only_calibration.py` v2** (cô lập thống kê DF/IDF Tier-1/2 khỏi Tier-3 `WORK_REPORT`, không hardcode từ khóa corpus), và bảo toàn `answer_status="no_answer"` khi thu hồi giữa chừng.
  - Kẹp cứng `as_of <= datetime.now(UTC)` tại cả `schemas/search.py`, `retrieval_service.py` và BE `ai-chat.service.ts` (ngăn lộ phiên bản `valid_from` tương lai).
  - **Thu hồi tức thời `TB4` phía SAG:** `POST /api/v1/auth/continuum-login` phát HS256 JWT kèm `iss="continuum-sag-session"`, `aud="sag-api"`, boot nonce `p_inst` (`SETNX continuum:sag:principal_rev:instance_id`), và ảnh chụp `p_epochs` (`u`, `o`, `p`, `pa`). Mọi route SAG trực tiếp (`require_project_read_principal`, `get_current_user`, `_authenticate_user_principal`) và bước hậu kiểm in-flight `verify_live_evidence_authorization` xác minh bằng 1 lệnh `MGET` Redis pooled RESP2 duy nhất (thu hồi hoặc Redis flush → `401` tức thì; Redis gián đoạn → fail-closed `503`).
  - **Tối ưu hiệu năng đồng thời an toàn principal:** `QueryEmbeddingCoalescer` (singleflight + micro-batching thích ứng `max_batch=6, window=12ms`, ưu tiên truy vấn tương tác trước indexing nền, cancellation-safe, hàng đợi hữu hạn `512`) và bộ đệm `OrderedDict` LRU khóa luồng **chỉ** ánh xạ hàm thuần `(model_signature, exact_text) → list[float]` (0 chia sẻ kết quả/ACL giữa người dùng), cùng Qdrant `httpx.Limits` `64/32`.
- **Frontend (`DATN_FE`):**
  - Giữ một tệp `src/messages/{en,vi}.json` với 6 namespace sở hữu tách biệt (`aiShared` 38, `knowledgeSearch` 78, `taskAssistant` 72, `knowledgeGap` 209, `captureAssistant` 79, `handoverCopilot` 262 — tổng `738` lá mới cộng bản vá `V-G13-01` & `ui-ux`) đăng ký trong `ADMIN_NAMESPACES`.
  - Văn bản AI chỉ render qua `AssistantMarkdownContent.tsx` (không `dangerouslySetInnerHTML`, không `innerHTML`, không `localStorage`/`sessionStorage` chứa dữ liệu AI); nút kích hoạt tiện ích AI Companion & Quick Chat tích hợp vào `AppHeader` (loại bỏ hoàn toàn chồng lấn widget nổi trên 20/20 màn hình `S01–S20`, kiểm chứng độc lập đạt `20/20 >= 9.50/10`).

---

## 3. Đặc tả Quy trình Nghiệp vụ cho 5 Tính năng Sản phẩm

### 3.1 G06 — Semantic & Hybrid Knowledge Search (Tìm kiếm tri thức)
- **Điểm vào UI:** `/knowledge` (`KnowledgeWorkspaceHub` chuyển đổi `Search | Universe`, giữ nguyên `KnowledgeUniverseWorkspace.tsx`) + banner tái xác thực `?sourceRef=` trong `AiChatWorkspace.tsx`.
- **Endpoints:** `POST /api/v1/ai-chat/projects/:projectId/knowledge-search` và `POST /api/v1/ai-chat/projects/:projectId/knowledge-search/resolve-source`.
- **Luồng nghiệp vụ:**
  1. Thành viên `ACTIVE` của Project nhập truy vấn EN/VI và tùy chọn lọc thực (`sourceTypes` chỉ gồm `PROJECT_DOCUMENT | WORK_REPORT | SAG_DOCUMENT`, từ chối `WORK_NOTE` và `asOf` bằng `400 VALIDATION_FAILED`; `taskId`; `versionNo`; phân trang `page`/`pageSize ≤ 20`).
  2. BE gọi `AiEvidenceService.retrieve` (`answer_mode: "none"`, `generationCalls: 0`) → SAG chạy bộ hiệu chuẩn hậu-ACL `search_only_calibration.py` v2 (số kết quả thích ứng `< Top-K` khi ít đoạn phù hợp, cô lập thống kê DF/IDF Tier-1/2 khỏi Tier-3 `WORK_REPORT`) → BE tái kiểm tra sống qua `WorkNotesService.resolveContinuumSourcesBySagDocumentIds` (cách ly báo cáo cá nhân giữa đồng nghiệp ngang cấp, chỉ tác giả và Leader đọc được) và lọc `taskId` theo `verifiedTaskIds` của người xem.
  3. Không trả điểm số `%` giả, không trả `authzFilteredCount` hay thống kê SAG thô; kết quả rỗng do không khớp và rỗng do bị chặn quyền trả cấu trúc đồng nhất (`NO_AUTHORIZED_EVIDENCE`, chống count/existence oracle); FE hiển thị đầy đủ 8 trạng thái (có kết quả, `< Top-K`, không khớp, không có nguồn đủ quyền, lỗi provider, lỗi index, nguồn bị thu hồi, phản hồi cũ).
  4. Khi người dùng bấm **Open source** hoặc **Open in AI Chat**, FE gửi tham chiếu đục (`sagDocumentId`, `documentVersionId`, `versionNo`) tới `resolve-source` để tái kiểm tra quyền sống; nguồn đã thu hồi/không hợp lệ trả đồng nhất `404 SOURCE_NOT_AVAILABLE`.

### 3.2 G12 — Contextual Task AI Assistant (Trợ lý công việc)
- **Điểm vào UI:** Nút `Ask AI` trong `WorkItemDetailDialog.tsx` mở drawer render qua `createPortal(..., document.body)` (`z-999999`), chỉ hiển thị khi `GET .../ai-features` trả `TASK_ASSISTANT: true`.
- **Endpoints:** `GET /api/v1/ai-chat/projects/:projectId/tasks/:taskId/assistant/context` và `POST /api/v1/ai-chat/projects/:projectId/tasks/:taskId/assistant`.
- **Luồng nghiệp vụ:**
  1. BE giải quyết quyền `ACTIVE` Project Member + quyền đọc Task; tải dữ kiện vận hành từ MongoDB (`TaskWorkspaceService`, `listTaskHistory`, parent/subtasks trong cùng Project, danh sách thành viên chỉ lấy `fullName`, liên kết Handover lọc theo quyền người gọi, và `unreviewedNotesCount` chỉ đếm số lượng — không đọc nội dung Task Note).
  2. Câu hỏi thuần vận hành được trả lời xác định trực tiếp từ MongoDB (`OPERATIONAL_FACT`, `citations: []`, `0` lời gọi SAG/LLM); câu hỏi tri thức/kết hợp chỉ gửi câu hỏi người dùng đã làm sạch tới `AiEvidenceService.groundedAnswer` (không trộn mô tả/bình luận Task làm chỉ dẫn prompt), ưu tiên tài liệu gắn Task.
  3. Mọi yêu cầu sửa/chuyển giao/duyệt/đóng Task bị chặn xác định (`ACTION_NOT_PERMITTED_FOR_AI`, `0` lệnh gọi LLM, `0` ghi DB).
  4. Không tạo thread AI Chat mới; trạng thái hội thoại chỉ lưu trong bộ nhớ phiên FE theo khóa `{userId, orgId, projectId, taskId, contextRevision}`, tự hủy bằng `AbortController` khi chuyển Task/đăng xuất và hỗ trợ `strictRevisionCheck` (`409 STALE_CONTEXT`).

### 3.3 G09 — Intelligent Knowledge Gap Detection (Khoảng trống tri thức)
- **Điểm vào UI:** Mục điều hướng nhóm Project có cổng cờ `/projects/[projectId]/knowledge-gaps` (`KnowledgeGapWorkspace.tsx`) + thành phần dùng chung `<HandoverKnowledgeGapsPanel />` nhúng trực tiếp vào G10 Handover Workspace.
- **Endpoints (10 tuyến dưới `/api/v1/projects/:projectId/knowledge-gaps`):** `GET /findings`, `POST /detect`, `GET /findings/:findingId`, `POST /findings/:findingId/recheck`, `POST /findings/:findingId/explain`, `POST /findings/:findingId/remediate`, `GET /records`, `POST /records`, `PATCH /records/:recordId`, `POST /records/:recordId/resolve`.
- **Tách biệt vòng đời (`DEC-W4-011` / `OD-G09-01`):**
  - `knowledge_gap_findings` (bộ phát hiện xác định, `ACTIVE → CLEARED → REOPENED`, khóa `findingKey` SHA-256 idempotent, khóa đồng thời `knowledge_gap_runs`): chỉ lưu ID + dữ kiện quy tắc cấu trúc + tham chiếu đục (C06), tái ủy quyền từng nguồn theo người xem trên mỗi lần đọc. Member thường thấy `scopeLevel: "ENTITY_SCOPED"` với `projectSummary: null` (chống count oracle) và nhận `403` nếu gọi `POST /detect` (`OD-G09-03`).
  - `knowledge_gaps` (hồ sơ chính thức DATN-413 R0.8, `OPEN → IN_PROGRESS → RESOLVED`, cấm `IGNORED`, cấm tự đóng/mở lại): chỉ được tạo và đóng bởi thao tác tường minh của con người (`Idempotency-Key`, `expectedVersion` CAS `409 STALE_CONTEXT`, D-07 note + resolver + timestamp + references).
- **Ma trận quy tắc công bố minh bạch:** `GAP-01..GAP-07` & `GAP-09` được hỗ trợ xác định (`0` LLM calls; không bao giờ đánh dấu tài liệu cũ vẫn còn hiệu lực là lỗi; tách rõ `FAILED` indexing khỏi thiếu tri thức; khi nguồn phụ thuộc/SAG ngừng hoạt động trả `EVALUATION_UNAVAILABLE` thay vì báo khỏe; theo đặc tả hiện hành và `DEC-W4-023`, `GAP-01` chỉ áp dụng cho tài liệu/tác vụ trong phạm vi bàn giao); **`GAP-08 = NOT_APPLICABLE`** (chưa có chính sách bắt buộc liên kết tri thức); **`GAP-10 = NOT_IMPLEMENTED`** (không có quy trình phủ sở hữu và cấm chấm điểm rủi ro/năng suất nhân sự). Giải thích AI tùy chọn nằm sau cờ `AI_KNOWLEDGE_GAP_EXPLANATION_ENABLED` và hạ cấp êm về giải thích xác định khi LLM ngừng.

### 3.4 G13 — AI Work Note Assistant (G13a) & Periodic Work Report Assistant (G13b)
- **Điểm vào UI:** Nhúng trong trình soạn thảo hiện có (`TaskNotesPanel.tsx` cho v1, `WorkNoteComposer.tsx` cho v2, `ProjectWorkReportsWorkspace.tsx` cho báo cáo định kỳ), cổng hóa qua `GET .../ai-features`.
- **Endpoints (6 tuyến mới + 1 tuyến cũ gia cố):**
  - G13a: `POST /api/v1/capture/projects/:projectId/assistant/work-notes/{propose, proposals/:proposalId/apply, proposals/:proposalId/discard}`
  - G13b: `POST /api/v1/capture/projects/:projectId/assistant/work-reports/:reportId/{propose, proposals/:proposalId/apply, proposals/:proposalId/discard}`
  - Gia cố tương thích ngược: `POST /api/v1/capture/projects/:projectId/work-reports/:reportId/ai/auto-draft`.
- **Luồng nghiệp vụ & bất biến chống bịa đặt:**
  - **G13a:** Chuẩn hóa 10 mục §16.3 sang cả hai lược đồ `v1_fields` và `v2_markdown`, làm rõ câu chữ nhưng bảo toàn mã định danh/phiên bản/phủ định kỹ thuật, chỉ ra 6 mã thông tin thiếu (`WorkNoteMissingInfoItem` bổ sung trường cấu trúc `field` cùng bộ lọc phủ định mức mệnh đề EN/VI `hasAffirmativeClause` tránh nhận nhầm các cụm như `"chưa chạy load test"` hay `"chưa deploy production"` là đã hoàn tất) + câu hỏi làm rõ, gợi ý tham chiếu đủ điều kiện qua `AiEvidenceService.retrieve` (`0` LLM calls, `autoAttached: false`, loại trừ Tier-4), so sánh bản gốc vs đề xuất và áp dụng có chọn lọc.
  - **G13b:** Thu thập hoạt động theo nửa khoảng chặt `[periodStart, periodEnd)` + múi giờ IANA (`400 INVALID_REPORT_PERIOD` nếu vượt cửa sổ báo cáo), quy kết tác giả nghiêm ngặt (không trộn việc người khác, không suy luận đóng góp từ assignment thuần, không bịa giờ/chỉ số), phân 5 nhóm (`completed`, `in_progress`, `planned`, `blocked`, `unknown`) kèm provenance và bọc `<UNTRUSTED_ACTIVITY_DATA>` khi dùng LLM. Ở chế độ Standalone Gateway (`gw-capture`), `WorkNotesAuthorizationService` hỗ trợ fallback `/internal/` và xác minh `project_memberships` qua `iamConnection.db` cho tài khoản Member thường (`PRE-GW-CAP-01`).
  - **Ràng buộc an toàn:** Chỉ chính tác giả được gọi (`403` cho người khác/reviewer); chỉ áp dụng khi `baseDraftRevision`/`baseReportVersion` + `baseContentHash` còn khớp và tham chiếu chọn vẫn qua kiểm tra ACL sống (`409 STALE_CONTEXT`); `apply` chỉ trả về buffer bản nháp để người dùng tự bấm **Lưu → Gửi duyệt → Người duyệt độc lập phê duyệt**.
  - **Sửa lỗi tương tác outbox đã phát hiện trong Wave 4:** `knowledge-outbox.consumer.ts` kẹp `WORK_REPORT.effectiveFrom = min(periodEnd, reviewedAt ?? updatedAt)` để báo cáo định kỳ được duyệt sớm trước cuối tuần trở nên tìm kiếm được ngay trong G06 sau khi index.

### 3.5 G10 — AI Handover Copilot (Trợ lý bàn giao)
- **Điểm vào UI:** Mục `Copilot` có cổng cờ trong `HandoverParticipantSectionBar`, `HandoverParticipantWorkspace`, `HandoverDetailWorkspace` và `AppSidebar.tsx` (`ShootingStarIcon`).
- **Endpoints (6 tuyến dưới `/api/v1/handover/projects/:projectId/handovers/:handoverId/copilot`):** `GET /copilot`, `POST /copilot/plans`, `POST /copilot/plans/:planId/review`, `PUT /copilot/plans/:planId/reading-progress`, `POST /copilot/clarifications`, `POST /copilot/ask`.
- **Luồng nghiệp vụ & bất biến Handover:**
  - Phân quyền chặt theo vai trò gắn trên Handover (`SUCCESSOR` B, `COORDINATOR` D / Leader, `DEPARTING` A); từ chối `404` đối với người ngoài phạm vi (C, Manager không là thành viên `OD-G10-03`, Outsider, Platform Operator, và **người kế nhiệm cũ `B_old`** ngay khi đổi người nhận).
  - Lưu trữ tách biệt hoàn toàn với `handover_revisions` bất biến và `handover_acceptances` qua 2 collection mới trong `continuum_handover`: `handover_copilot_plans` (giảm thiểu dữ liệu C06: chỉ lưu ID/enum/ràng buộc `{handoverId, revisionId, assignmentVersion, successorUserId}`, không lưu tiêu đề/snippet) và `handover_copilot_reading_progress` (tiến độ cá nhân riêng tư `UNREAD|OPENED|READ`, không bao giờ đồng nghĩa chấp nhận bàn giao).
  - Phát hiện 5 lý do lỗi thời (`REVISION_CHANGED`, `ASSIGNMENT_CHANGED`, `EVIDENCE_OUTDATED`, `EVIDENCE_REVOKED_OR_DENIED`, `HANDOVER_TERMINAL`), lọc sạch nguồn thu hồi khỏi cả `items` và `evidenceDeps` trên mỗi lần đọc, và cách ly tuyệt đối `B1 → B2` (`B2` không kế thừa plan, `latestStalePlanMeta`, tiến độ đọc hay hội thoại Ask-AI của `B1`).
  - Nhúng trực tiếp G09 (`KnowledgeGapService.getFindingsForHandover` & `<HandoverKnowledgeGapsPanel />`), hỗ trợ duyệt kế hoạch tùy chọn của Coordinator D (`OD-G10-02`, `isMandatory: false`), gợi ý câu hỏi làm rõ hỗ trợ bản địa hóa có cấu trúc (`templateKey`/`templateParams`), chỉ cho phép gửi câu hỏi làm rõ thành follow-up khi gắn với mục revision hiện hành qua `HandoverWorkflowService.acknowledgeHandoverItem(..., NEEDS_CLARIFICATION)` (`OD-G10-01`), và chặn mọi yêu cầu chấp nhận/chuyển giao/hoàn tất/offboard bằng `ACTION_NOT_PERMITTED_FOR_AI`.
  - **Hành vi sau hoàn tất / hủy (`COMPLETED` / `CANCELLED`):** Khi Handover ở trạng thái `COMPLETED`, `GET /copilot`, `POST /copilot/ask` (chỉ đọc) và `PUT /reading-progress` (riêng `SUCCESSOR`, `403` cho `COORDINATOR`) vẫn hoạt động để hỗ trợ tiếp quản tri thức hậu bàn giao; mọi endpoint đột biến (`POST /plans`, `POST /plans/:id/review`, `POST /clarifications`) bị khóa cứng **`409 HANDOVER_NOT_OPEN`** và mọi prompt EN/VI yêu cầu mở lại hoặc sửa phiên bản đã xuất bản bị từ chối xác định **`ACTION_NOT_PERMITTED`** (`suggestedActions: []`, `0` gọi LLM). Khi `CANCELLED`, cả `POST /copilot/ask` và `PUT /reading-progress` bị chặn cứng **`409 HANDOVER_CANCELLED`**.

---

## 4. Hướng dẫn Cấu hình, Cờ tính năng & Chính sách An toàn

### 4.1 7 Cờ Tính năng Chính thức của Wave 4 (`DATN_BE`)
Tất cả được kiểm định bởi Joi trong `DATN_BE/src/config/env.validation.ts` và mặc định `false` trong mã nguồn lẫn `.env.example` (khi `false`, mọi tuyến liên quan trả `404 AI_FEATURE_DISABLED`; FE phát hiện qua `GET /api/v1/ai-chat/projects/:projectId/ai-features` — **không có `NEXT_PUBLIC_AI_*`**):

| Biến môi trường (`DATN_BE`) | Tính năng | Mặc định mã nguồn | Môi trường tích hợp cô lập | Đề xuất phát hành (sau duyệt) |
|---|---|---|---|---|
| `AI_KNOWLEDGE_SEARCH_ENABLED` | G06 Knowledge Search | `false` | `true` | Bật theo giai đoạn (`true` sau khi chạy smoke) |
| `AI_TASK_ASSISTANT_ENABLED` | G12 Task Assistant | `false` | `true` | Bật sau khi xác minh LLM thật (Gate J) |
| `AI_KNOWLEDGE_GAP_ENABLED` | G09 Knowledge Gap (quy tắc xác định) | `false` | `true` | Bật sau khi áp dụng migration G09 |
| `AI_KNOWLEDGE_GAP_EXPLANATION_ENABLED` | G09 giải thích LLM tùy chọn | `false` | `true` (hạ cấp êm về xác định khi tắt/LLM lỗi) | Giữ `false` cho đến khi bật LLM đã duyệt |
| `AI_WORK_NOTE_ASSISTANT_ENABLED` | G13a Work Note Assistant | `false` | `true` | Bật chế độ xác định trước (`WORKNOTE_AGENT_ENABLED=false`) |
| `AI_WORK_REPORT_ASSISTANT_ENABLED` | G13b Periodic Work Report Assistant | `false` | `true` | Bật chế độ xác định trước (`WORK_REPORT_AI_ENABLED=false`) |
| `AI_HANDOVER_COPILOT_ENABLED` | G10 Handover Copilot | `false` | `true` | Bật sau khi áp dụng migration G10 & xác minh Q&A LLM |

### 4.2 Cờ Capture hiện hữu, Cấu hình Bảo mật TB4 / Hiệu năng & Cờ An toàn Bắt buộc Giữ Tắt
- **Phân tách cờ sản phẩm vs cờ thực thi mô hình (`DATN_BE`):** 7 cờ `AI_*_ENABLED` điều khiển bề mặt sản phẩm; 2 cờ `WORKNOTE_AGENT_ENABLED=false` và `WORK_REPORT_AI_ENABLED=false` điều khiển nhánh gọi LLM của G13a/G13b. Khi tắt 2 cờ LLM này, G13a/G13b vận hành ở chế độ `DETERMINISTIC_STRUCTURED` / `SYMBOLIC_FALLBACK` với chi phí `$0.00` và chống bịa đặt tuyệt đối; chỉ bật `true` khi cấu hình provider LLM được phê duyệt cùng `WORKNOTE_AGENT_SECURITY_GATEWAY_MODE=enforce` (lưu ý `WorkNoteXkiroClient` hiện trỏ cố định `api.xkiro.com`).
- **Cấu hình thu hồi trực tiếp `TB4` & tối ưu đồng thời (`DATN_BE` & `sag-laya-integration`):**
  - `CONTINUUM_PRINCIPAL_REVOCATION_PREFIX` / `SAG_CONTINUUM_PRINCIPAL_REVOCATION_PREFIX` (mặc định chuẩn chung `continuum:sag:principal_rev`) và `SAG_CONTINUUM_PRINCIPAL_REVOCATION_REQUIRED` (tự động bật fail-closed khi `SAG_REDIS_URL` được đặt hoặc `environment == "prod"`): bắt buộc `DATN_BE` và `SAG` kết nối **cùng một cụm Redis** (HA Sentinel/Cluster trên production).
  - Tối ưu đồng thời SAG: `SAG_EMBEDDING_COALESCER_ENABLED=true`, `SAG_EMBEDDING_MICROBATCH_MAX_SIZE=6` (production GPU khuyến nghị `16`), `SAG_EMBEDDING_MICROBATCH_WINDOW_MS=12`, `SAG_EMBEDDING_COALESCER_MAX_INFLIGHT_BATCHES=2`, `SAG_EMBEDDING_COALESCER_MAX_QUEUE_SIZE=512`, `SAG_QDRANT_MAX_CONNECTIONS=64`, `SAG_QDRANT_MAX_KEEPALIVE_CONNECTIONS=32`.
- **Cờ an toàn SAG bắt buộc giữ `false`:**
  - `SAG_STREAMING_PROGRESSIVE_ENABLED=false`
  - `SAG_MCP_CODEMODE_ENABLED=false`
  - `SAG_SEARCH_PROPAGATION_ADAPTIVE_FAST_PATH_ENABLED=false`
  - `SAG_OPERATIONAL_PLANE_ENABLED=false` & `OPERATIONAL_IPC_ENABLED=false`
  - Giữ nguyên ACL trước ANN, `knowledge_eligible=true` bắt buộc, Version Gate, Revocation Guard và `Cache-Control: no-store`.

---

## 5. Tóm tắt Triển khai, Migration & Rollback An toàn

Chi tiết thao tác từng lệnh được trình bày đầy đủ tại `WAVE4_AI_PRODUCT_EXPANSION/reports/22_DEPLOYMENT_AND_ROLLBACK_GUIDE.md`. Tóm lược kiến trúc thay đổi dữ liệu:
1. **PostgreSQL & Qdrant (`sag-laya-integration`):** Không có migration mới trong Wave 4; điều kiện tiên quyết bắt buộc là đã áp dụng migration `0017` (Wave 3.5), có payload index `knowledge_eligible: bool` trên Qdrant và kiểm tra `backfill_knowledge_eligible.py --dry-run --check-drift --fail-on-drift` đạt `0` drift.
2. **MongoDB (`DATN_BE` — 2 migration cộng thêm mới, 0 sửa đổi migration cũ):**
   - `scripts/migrations/20261216-knowledge-gap-findings.mjs` (DB `continuum_lifecycle`): tạo 2 collection mới (`knowledge_gap_findings`, `knowledge_gap_runs`) + 8 index cộng thêm (gồm 2 index cộng thêm trên `knowledge_gaps`). Hỗ trợ `--dry-run` (SHA-256), `--apply --expected-report-sha256=...`, và `--rollback` không xóa dữ liệu.
   - `scripts/migrations/20261216-handover-copilot-plans.mjs` (DB `continuum_handover`): tạo 2 collection mới (`handover_copilot_plans`, `handover_copilot_reading_progress`) + 5 index cộng thêm. Không sửa bất kỳ collection nào trong 9 collection Handover V2.
3. **Rollback 0-downtime:** Tắt từng biến `AI_*_ENABLED=false` → mọi tuyến AI trả `404 AI_FEATURE_DISABLED`, FE tự ẩn bề mặt qua `GET .../ai-features`, toàn bộ luồng Wave 1–3.5 hoạt động bình thường; dữ liệu trong các collection mới được bảo toàn phục vụ kiểm toán.

---

## 6. Tuyên bố Nghiên cứu Được Chứng minh & Giới hạn Trung thực

Tuân thủ nguyên tắc trung thực khoa học (Wave 3 / Wave 3.5 / §25):
- **Phân tách bắt buộc 5 lớp bằng chứng:**
  1. `DETERMINISTIC_FIXTURE` (quy tắc xác định G09, dữ kiện vận hành G12, chuẩn hóa xác định + bộ lọc phủ định EN/VI G13a/b đạt `G13-M3 = 6/6 = 100%`, kế hoạch đọc & kiểm soát hậu hoàn tất G10): đã xác minh thực tế trên stack cô lập (`130/130 BUSINESS_E2E_TESTED`, `13/13` Kịch bản Vàng hậu sửa lỗi) với chi phí `$0.00`.
  2. `LIVE_REAL_MODEL` (chỉ áp dụng cho **embedding cục bộ `Qwen/Qwen3-Embedding-0.6B`** phục vụ truy xuất G06 `0` LLM calls): trên **tập kiểm định độc lập khóa SHA-256 `holdout_v2` (`n = 30`, 100% hợp lệ ACL)** đạt **`Hit@5 = 21/21 (100.0% PASS)`**, **`Recall@5 = 0.9762 (PASS)`**, **`MRR@5 = 1.0000 (PASS)`**, **`Relevance@5 = 42/51 (82.35% PASS, +22.9pp)`**, **`Multi-hop = 7/7 (100%)`**, **`False-empty = 0/21`**, **`Locator = 60/60`**, **`Version = 5/5`**, **`Must-not-retrieve = 0/30`**, **`Generation calls = 0/30`**, **`p50 = 271.6ms / p95 = 415.4ms (PASS)`**, với đánh đổi công bố trung thực **`Empty-honesty = 4/7 (57.1% FAIL, 0 rò rỉ)`**; trên **tập hồi quy đóng băng (`n = 28`)** đạt **`Relevance@5 = 27/32 (84.38% PASS, +31.9pp)`**, **`Recall@5` độ nhạy ACL `= 0.8056 (PASS)`**, **`Multi-hop = 2/2 (100%)`**, **`p50 = 280.7ms / p95 = 373.9ms (PASS)`**, trong khi **`Hit@5` cố định `= 15/19 (78.95% FAIL)`** (`15/18 = 83.3%` độ nhạy ACL do 2 câu diễn giải EN thuần túy + 1 câu VI chéo ngôn ngữ). Đánh giá chất lượng G06 tổng thể được báo cáo trung thực là **`PARTIAL` (`LIVE_REAL_MODEL`)**.
  3. `MOCK_PROVIDER` + kiểm chứng thực nghiệm mô hình cục bộ nhỏ `$0.00` (`Qwen2.5-1.5B-Instruct` CPU `bfloat16` `:18110`): server mô phỏng `:18109` dùng để kiểm chứng đường ống tích hợp, bất biến bảo mật, trích dẫn, từ chối hành động cấm và giao diện trình duyệt; phép thử thực tế trên `Qwen2.5-1.5B-Instruct` (`0.60–0.72 tok/s`, `stream=true → 400`, 4/4 lệnh gọi xuyên ngăn xếp suy giảm an toàn `HTTP 200` khi chạm trần timeout) chứng minh mô hình CPU `1.5B` **không khả thi vận hành và không tương đương mô hình thương mại** (`commercialParityClaim = false`).
  4. `LIVE_AI_TEST_BLOCKED` (chưa phê duyệt hạn mức chi phí API thương mại, chi tiêu trả phí thực tế = **`$0.000000` USD**): chất lượng sinh câu trả lời thực tế của mô hình thương mại (`Qwen/Qwen3-30B-A3B-Instruct-2507` / judge `DeepSeek-V3.2`) trên G12, G13 `LLM_HYBRID`, G10 Q&A, G09 AI explain và chỉ số `P-M3` **chưa được thực thi**.
  5. `HUMAN_EVALUATION`: **`NOT_EXECUTED`** (bao gồm chỉ số hiệu quả bàn giao do con người đánh giá `G10-M11`); không tạo hay nội suy điểm đánh giá con người.
- **Mô hình nhất quán thu hồi phân tán đã đo thực tế (ĐÃ ĐÓNG Priority 0 `TB4`):**
  - Qua BE Monolith/Gateway: thu hồi thành viên/vai trò/đổi Successor `B1→B2` có hiệu lực **`0 giây`** (đọc đồng bộ MongoDB); thu hồi tài liệu (`Capture REVOKE`) mất `~0.6–1.25 giây` thực thi API và đạt `0` rò rỉ ngay sau HTTP `200` trên cả BE lẫn trực tiếp SAG TB4.
  - Kết nối trình duyệt gọi thẳng SAG `:8000` bằng HS256 SAG JWT hoặc đổi mã `POST /sag-exchange` sau thu hồi tư cách thành viên/đình chỉ tài khoản/đăng xuất/đặt lại mật khẩu/phát hiện trộm refresh token (`TB4`): **đã đóng hoàn toàn cửa sổ tồn dư `300s/900s` xuống `0 giây`** (nhất quán đa replica tức thời, `0` độ trễ outbox) bằng epoch đơn điệu + boot nonce `p_inst` trên cụm Redis dùng chung `continuum:sag:principal_rev` + tái kiểm tra sống 5 collection tại `sag-exchange` + fail-closed `401` khi Redis flush và **`503` / `503 REDIS_UNAVAILABLE`** (`H-05`) khi Redis gián đoạn (`8/8` bypass BEFORE → **`0/8` AFTER**, `33/33` kiểm chứng live độc lập PASS, `0/32` JWT thô trong log).
- **Hiệu năng đồng thời & phân tách trần phần cứng CPU cục bộ:** `QueryEmbeddingCoalescer` + LRU + pooling đưa BE `warm_cached c=10` xuống `1,939 ms` (`0%` lỗi, `-52.1%`), BE `cold_shared c=10` từ `100% 502` xuống `0%` lỗi (`p95 4,213 ms`, `-84.7%`), SAG `cold_distinct c=5` từ `40% 503` xuống `0%` lỗi (`-36.8%`); truy vấn đồng thời cao `cold_distinct c=5/10` trên môi trường đánh giá `$0.00` bị giới hạn bởi trần vật lý PyTorch CPU `bf16` (`1×10` batch trực tiếp `:18089` tốn `20.24s`), cần provider GPU/cloud trên production.
