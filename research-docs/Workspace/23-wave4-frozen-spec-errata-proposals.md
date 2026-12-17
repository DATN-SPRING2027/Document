# 23 · Đề xuất Errata & Bổ sung Tài liệu Cốt lõi Đóng băng — Continuum AI Wave 4

> **Trạng thái phê duyệt:** **`PROPOSED — AWAITING EXPLICIT OWNER APPROVAL`** (Chưa áp dụng; chưa sửa đổi bất kỳ tệp đóng băng nào)  
> **Ngày lập:** `2026-12-16`  
> **Quy tắc tuân thủ:** [`Document/.agents/rules/strict-core-specs-freeze.md`](../../.agents/rules/strict-core-specs-freeze.md) §2  
> **Chứng nhận tuân thủ đóng băng:** Trong toàn bộ nhánh `docs/Thang-wave4-ai-product-expansion` (`wave4-docs`), **0 tệp** trong `architecture/`, `database-design/`, `deploy/` và `README.md` bị chỉnh sửa. Tài liệu này đóng gói toàn bộ đề xuất cập nhật cần có nếu chủ dự án (Thắng) đồng ý mở khóa sửa đổi các tài liệu cốt lõi sau khi nghiệm thu Wave 4.

---

## 1. Bảng Tổng hợp Các Tệp Đóng băng Cần Cập nhật Sau Phê duyệt

| # | Tệp đóng băng trong `Document` | Phạm vi thay đổi đề xuất | Tác động liên đới | Trạng thái |
|---|---|---|---|---|
| **ERR-W4-01** | `architecture/01_SYSTEM_TOPOLOGY.md` | Bổ sung ánh xạ 27 tuyến HTTP mới của Wave 4 vào bảng định tuyến Gateway (`GatewayAiController` → `AI_ENGINE_SERVICE_URL`, `GatewayHandoverController` → `HANDOVER_SERVICE_URL`) và xác nhận cả 5 module Wave 4 đều chạy được ở cả Monolith (`AppModule`) lẫn Gateway host (`HandoverModule`). | Gateway Nginx/Ingress, `DATN_BE/src/gateway/`, tài liệu vận hành. Không đổi cổng dịch vụ. | **CHỜ DUYỆT** |
| **ERR-W4-02** | `architecture/02_FRONTEND_NEXTJS.md` | Ghi nhận cơ chế khám phá tính năng AI qua runtime BFF (`GET /api/v1/ai-chat/projects/:projectId/ai-features`, không dùng `NEXT_PUBLIC_AI_*`), hub `/knowledge` (`KnowledgeWorkspaceHub`), tuyến `/projects/[projectId]/knowledge-gaps`, drawer `createPortal` trong `WorkItemDetailDialog`, nút tiện ích `AI Companion` & `Quick Chat` trên `AppHeader` (loại bỏ chồng lấn widget nổi trên toàn bộ 20 màn hình `S01–S20`), và 6 namespace i18n mới trong `ADMIN_NAMESPACES` (`aiShared`, `knowledgeSearch`, `taskAssistant`, `knowledgeGap`, `captureAssistant`, `handoverCopilot` — 738 lá mới + bản vá EN/VI). | `DATN_FE` App Router, i18n parity, TailAdmin modal/drawer stacking rules. | **CHỜ DUYỆT** |
| **ERR-W4-03** | `architecture/03_SERVICES_DEEP_DIVE.md` | Bổ sung mô tả 6 module/nhóm dịch vụ BE mới: `shared-ai` (trong `AiEngineModule`), `KnowledgeSearchModule` (G06), `TaskAssistantModule` (G12), `KnowledgeGapModule` (G09), `CaptureAssistantModule` (G13a/b kèm bộ lọc phủ định mệnh đề EN/VI), `HandoverCopilotModule` (G10 kèm chế độ chỉ đọc sau `COMPLETED` & chặn `CANCELLED`), cùng `PrincipalRevocationService` + `SagPrincipalVerificationService` (TB4), `redis-error.util.ts` (`H-05` `503 REDIS_UNAVAILABLE`), bản vá `knowledge-outbox.consumer.ts` (`effectiveFrom <= reviewedAt`), `PRE-PROJ-01` (`{ session, ordered: true }`) và `PRE-GW-CAP-01` (`WorkNotesAuthorizationService` `/internal/` + `iamConnection.db`). | Kiến trúc nội bộ `DATN_BE` (không tạo microservice mới; tái sử dụng boundary hiện có). | **CHỜ DUYỆT** |
| **ERR-W4-04** | `architecture/04_STORAGE_MESSAGING_AI.md` | Bổ sung hợp đồng truy xuất chỉ tìm kiếm `answer_mode: "none" \| "grounded"` trên SAG `POST /api/v1/search` (0 lệnh gọi LLM, `save_exploration` bỏ qua khi `none`/thu hồi, kẹp `as_of <= now_utc`, `filter_live_authorized_sections` fail-closed tái sử dụng `AsyncSession`), bộ hiệu chuẩn hậu-ACL `search_only_calibration.py` v2 (cô lập DF/IDF Tier-1/2 khỏi Tier-3), lớp tối ưu đồng thời an toàn principal `QueryEmbeddingCoalescer` (singleflight + micro-batching theo `(model_signature, exact_text)`), `OrderedDict` LRU, Qdrant `httpx.Limits` `64/32`, và chính sách 3 đường sinh P1/P2/P3. | `sag-laya-integration`, `DATN_BE` `AiChatService`/`AiEvidenceService`. Tương thích ngược 100% (`default="grounded"`). | **CHỜ DUYỆT** |
| **ERR-W4-05** | `architecture/05_SECURITY_AND_GOVERNANCE.md` | Bổ sung bảng bất biến bảo mật Wave 4 (`C01`–`C11`), xác nhận `Cache-Control: no-store` trên mọi endpoint AI, chính sách giảm thiểu dữ liệu C06 cho artifact AI lưu trữ (`knowledge_gap_findings`, `handover_copilot_plans`), khóa xác nhận `409 STALE_CONTEXT`, ánh xạ lỗi Redis fail-closed `503 REDIS_UNAVAILABLE` (`H-05`), và công bố **Mô hình Nhất quán Thu hồi Phân tán sau đóng Priority 0 `TB4`**: `0 giây` qua BE, `~0.6–1.25 giây` thu hồi tài liệu qua Capture→SAG, và **`0 giây` đối với SAG JWT trực tiếp TB4 & `sag-exchange`** thông qua monotonic epoch + boot nonce `p_inst` trên cụm Redis dùng chung `continuum:sag:principal_rev` (`401` khi thu hồi/flush, `503` fail-closed khi Redis gián đoạn). | Kiểm toán bảo mật, chính sách RBAC (Trap 5), tài liệu phòng thủ prompt injection. | **CHỜ DUYỆT** |
| **ERR-W4-06** | `database-design/04_SVC_LIFECYCLE_SCHEMA.md` | Bổ sung 2 collection mới trong `continuum_lifecycle` (`knowledge_gap_findings` với 4 index, `knowledge_gap_runs` với 2 index) và 2 index cộng thêm trên collection hiện có `knowledge_gaps` (`idx_kg_org_project_finding`, `uq_kg_org_project_actor_idempotency`) tương ứng migration `DATN_BE/scripts/migrations/20261216-knowledge-gap-findings.mjs` (hỗ trợ `--rollback --dry-run` xuất SHA-256 chỉ đọc trước khi thực thi rollback). | Không sửa đổi trường hiện có của `knowledge_gaps`; tuân thủ DATN-413 R0.8 (`OPEN/IN_PROGRESS/RESOLVED`, retention 90/365 ngày). | **CHỜ DUYỆT** |
| **ERR-W4-07** | `database-design/06_SVC_HANDOVER_SCHEMA.md` | Bổ sung 2 collection mới trong `continuum_handover` (`handover_copilot_plans` với 4 index gồm partial unique `copilot_plan_single_active_idx` theo `{organizationId, projectId, handoverId, schemaVersion}` với `status: 'ACTIVE'`, `handover_copilot_reading_progress` với 2 index) tương ứng 2 migration cộng thêm `20261216-handover-copilot-plans.mjs` và `20261217-handover-copilot-active-unique.mjs` (có kiểm kê trùng `ACTIVE` trước khi tạo index). Ghi rõ tách biệt tuyệt đối với 9 collection Handover V2 bất biến (`handover_revisions`, `handover_acceptances`, v.v.). | 100% additive; không ảnh hưởng Handover V1/V2; không tự xóa lịch sử khi phát hiện trùng `ACTIVE`. | **CHỜ DUYỆT** |
| **ERR-W4-08** | `deploy/docker-compose.*.yml` & `deploy/k8s/02-workloads.yaml` | Bổ sung 7 biến môi trường cờ tính năng Wave 4 (`AI_KNOWLEDGE_SEARCH_ENABLED`, `AI_TASK_ASSISTANT_ENABLED`, `AI_KNOWLEDGE_GAP_ENABLED`, `AI_KNOWLEDGE_GAP_EXPLANATION_ENABLED`, `AI_WORK_NOTE_ASSISTANT_ENABLED`, `AI_WORK_REPORT_ASSISTANT_ENABLED`, `AI_HANDOVER_COPILOT_ENABLED` — mặc định `false`), cấu hình cụm Redis HA dùng chung BE↔SAG cho `TB4` (`SAG_REDIS_URL`, `CONTINUUM_PRINCIPAL_REVOCATION_PREFIX` / `SAG_CONTINUUM_PRINCIPAL_REVOCATION_PREFIX=continuum:sag:principal_rev`, `SAG_CONTINUUM_PRINCIPAL_REVOCATION_REQUIRED=true` trên prod), quy tắc **chuyển đổi/rollback theo cặp BE+SAG tương thích bảo toàn TB4** (X01 — cấm chạy lưu lượng hỗn hợp BE cũ + SAG mới hoặc hạ riêng SAG về `ea56fee`), tham số hiệu năng SAG (`SAG_EMBEDDING_COALESCER_*`, `SAG_QDRANT_MAX_CONNECTIONS=64`), giữ tắt 5 cờ an toàn SAG/BE, và chạy đủ 3 migration MongoDB bổ sung trước khi bật cờ. | Triển khai Docker/K8s, Helm chart `DATN_BE/charts/continuum-ai/`. Không tự động bật trên production. | **CHỜ DUYỆT** |
| **ERR-W4-09** | `architecture/05_SECURITY_AND_GOVERNANCE.md` (§3.1 dòng 95–100) | Đồng bộ đặc tả `Refresh Token Rotation & Reuse Detection` theo quyết định chính sách **B04** đã được chủ dự án chốt (`BE-DATA-006 / Trap 3`): áp dụng cửa sổ ân hạn đa tab `10.000 ms` bao gồm (`0..10.000 ms`) cho token bị thu hồi do xoay vòng hợp lệ (`rotatedAt` đã ghi) và vẫn còn phiên kế tiếp đang hoạt động trong cùng `sessionId` → trả `CONCURRENT_ROTATION` (không cấp token mới, không thu hồi phiên, không tăng `mutationFence`); mọi tái sử dụng sau `10.000 ms` (`>= 10.001 ms`), hoặc sau đăng xuất chủ động (`rotatedAt` rỗng), hoặc không còn phiên kế tiếp → trả `REPLAYED`, thu hồi **toàn bộ phiên đang hoạt động của `userId`** (cô lập người dùng khác), tăng `users.mutationFence += 1` và kích hoạt `TB4` `bumpUser`. | `DATN_BE/src/services/iam/infrastructure/mongodb/authentication.repository.ts`, `authentication.refresh.mongodb.spec.ts`, `DATN_BE/docs/auth-session-refresh-a-02-status.md`. Không sửa trực tiếp tệp đóng băng `05_SECURITY_AND_GOVERNANCE.md` khi chưa mở khóa. | **CHỜ DUYỆT** |

---

## 2. Chi tiết Đề xuất Bổ sung Schema (`database-design/`)

### 2.1 Bổ sung cho `database-design/04_SVC_LIFECYCLE_SCHEMA.md` (G09 — `ERR-W4-06`)
- **Migration nguồn:** `DATN_BE/scripts/migrations/20261216-knowledge-gap-findings.mjs` (đã kiểm định chạy thực trên MongoDB 7.0 cô lập `rs0`).
- **Collection mới 1 — `knowledge_gap_findings`:**
  - Chức năng: lưu kết quả phát hiện quy tắc xác định (`GAP-01..07`, `GAP-09`), vòng đời `ACTIVE → CLEARED → REOPENED`, chỉ lưu ID + dữ kiện quy tắc có cấu trúc + tham chiếu đục (0 tiêu đề mật/snippet theo C06).
  - 4 Index:
    1. `uq_kgf_org_project_finding_key`: `{ organizationId: 1, projectId: 1, findingKey: 1 }` (`unique: true`)
    2. `idx_kgf_org_project_state_severity`: `{ organizationId: 1, projectId: 1, lifecycleState: 1, severity: 1, lastDetectedAt: -1 }`
    3. `idx_kgf_org_project_handover_state`: `{ organizationId: 1, projectId: 1, handoverId: 1, lifecycleState: 1 }`
    4. `idx_kgf_org_project_entity`: `{ organizationId: 1, projectId: 1, entityType: 1, entityId: 1 }`
- **Collection mới 2 — `knowledge_gap_runs`:**
  - Chức năng: khóa đồng thời (atomic lease) theo Project và lịch sử lượt chạy phát hiện.
  - 2 Index:
    1. `uq_kgr_org_project_active_lease`: `{ organizationId: 1, projectId: 1, leaseKey: 1 }` (`unique: true`, `partialFilterExpression: { state: 'RUNNING' }`)
    2. `idx_kgr_org_project_started`: `{ organizationId: 1, projectId: 1, startedAt: -1 }`
- **Collection hiện có `knowledge_gaps` (chỉ thêm 2 index cộng thêm, không sửa document cũ):**
  1. `idx_kg_org_project_finding`: `{ organizationId: 1, projectId: 1, sourceFindingId: 1, status: 1 }`
  2. `uq_kg_org_project_actor_idempotency`: `{ organizationId: 1, projectId: 1, reportedByUserId: 1, idempotencyKey: 1 }` (`unique: true`, `partialFilterExpression: { idempotencyKey: { $type: 'string' } }`)

### 2.2 Bổ sung cho `database-design/06_SVC_HANDOVER_SCHEMA.md` (G10 — `ERR-W4-07`)
- **Migration nguồn:** `DATN_BE/scripts/migrations/20261216-handover-copilot-plans.mjs` và migration bổ sung `DATN_BE/scripts/migrations/20261217-handover-copilot-active-unique.mjs` (đã kiểm định chạy thực trên MongoDB 7.0 cô lập `rs0`).
- **Collection mới 1 — `handover_copilot_plans`:**
  - Chức năng: lưu biểu diễn kế hoạch đọc Copilot gắn chặt `{organizationId, projectId, handoverId, revisionId, revisionNumber, assignmentVersion, successorUserId}`, chỉ lưu ID/enum/ràng buộc chứng cứ và lịch sử duyệt tùy chọn của Coordinator D (`OD-G10-02`), 0 tiêu đề/snippet mật (C06).
  - 4 Index:
    1. `copilot_plan_scope_lookup_idx`: `{ organizationId: 1, projectId: 1, handoverId: 1, status: 1, createdAt: -1 }`
    2. `copilot_plan_binding_idx`: `{ organizationId: 1, projectId: 1, handoverId: 1, revisionId: 1, assignmentVersion: 1, successorUserId: 1, status: 1 }`
    3. `copilot_plan_idempotency_idx`: `{ organizationId: 1, projectId: 1, handoverId: 1, generatedByUserId: 1, idempotencyKey: 1 }` (`unique: true`, `partialFilterExpression: { idempotencyKey: { $type: 'string' } }`)
    4. `copilot_plan_single_active_idx` (migration `20261217`, B01): `{ organizationId: 1, projectId: 1, handoverId: 1, schemaVersion: 1 }` (`unique: true`, `partialFilterExpression: { status: 'ACTIVE' }`) — bảo đảm duy nhất 1 kế hoạch `ACTIVE` trên mỗi phạm vi bàn giao, chỉ tạo sau khi kiểm kê không có scope trùng `ACTIVE`.
- **Collection mới 2 — `handover_copilot_reading_progress`:**
  - Chức năng: tiến độ đọc cá nhân riêng tư (`UNREAD | OPENED | READ`) của người kế nhiệm, tách biệt hoàn toàn với `handover_acceptances`.
  - 2 Index:
    1. `copilot_reading_progress_unique_idx`: `{ organizationId: 1, projectId: 1, handoverId: 1, revisionId: 1, assignmentVersion: 1, userId: 1, stepId: 1 }` (`unique: true`)
    2. `copilot_reading_progress_user_epoch_idx`: `{ organizationId: 1, projectId: 1, handoverId: 1, revisionId: 1, assignmentVersion: 1, userId: 1 }`

---

## 3. Đề xuất Cập nhật Mục lục `Document/README.md` (Tránh Xung đột Cục bộ)

Checkout chính `Document/README.md` hiện có chỉnh sửa cục bộ chưa commit của chủ dự án cho bộ tài liệu Handover `17`–`19`. Để tránh xung đột merge khi hợp nhất PR `docs/Thang-wave4-ai-product-expansion`, nhánh này **không sửa `README.md`**. Sau khi chủ dự án commit các thay đổi `17`–`19` trên `main`, có thể bổ sung 3 dòng sau vào mục lục `Document/README.md`:

```markdown
- [Wave 4 AI Product Expansion — Kiến trúc triển khai, quy trình 5 tính năng, cấu hình & giới hạn nghiên cứu](research-docs/Workspace/22-wave4-ai-product-expansion-workflows-and-specs.md)
- [Wave 4 — Đề xuất Errata & Bổ sung Tài liệu Cốt lõi Đóng băng (Chờ duyệt)](research-docs/Workspace/23-wave4-frozen-spec-errata-proposals.md)
- [Wave 4 AI Product Expansion — Hợp đồng OpenAPI 3.1.0 (27 endpoints mới)](research-docs/Workspace/contracts/wave4-ai-product-v1.openapi.yaml)
```

---

## 4. Ghi chú Bảo toàn Đồng bộ Tài liệu Wave 3.5 Đang Chờ Duyệt Trước Đó

Các đề xuất sửa đổi tài liệu đóng băng của Wave 3.5 (`WAVE35_SAG_HARDENING/research_corrections/frozen_spec_errata_proposal.md` liên quan `database-design/11_SAG_STORAGE_SCHEMA.md` cho cột `knowledge_eligible` của migration `0017` và `architecture/04_STORAGE_MESSAGING_AI.md`) vẫn giữ nguyên trạng thái chờ phê duyệt của chủ dự án và có thể được xem xét áp dụng cùng đợt với `ERR-W4-01..08` khi chủ dự án chấp thuận tường minh.
