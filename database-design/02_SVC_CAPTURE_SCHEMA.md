# Continuum AI — Schema Dịch Vụ Ghi Nhận Công Việc
## (Work Capture & Notes Schema - svc_capture)

> **Database:** `continuum_capture` (MongoDB 7.0)  
> **Service sở hữu độc quyền:** `svc_capture`  
> Nằm trong bộ tài liệu thiết kế Database Microservices Continuum AI. Xem [Mục lục](README.md).

---

## 1. Ranh Giới Nghiệp Vụ (Bounded Context)

`svc_capture` giải quyết bài toán cốt lõi: **Thu thập tri thức ngầm (Tacit Knowledge) của kỹ sư ngay khi họ đang viết code và sửa lỗi.**

1. **Cấu trúc 3 thành phần bắt buộc (What - How - Why):**
   - `whatDone`: Công việc cụ thể đã làm.
   - `howSolved`: Chi tiết kỹ thuật, thuật toán, thư viện được sử dụng để giải quyết.
   - `whyThisWay`: Lý do chọn giải pháp này (So sánh giải pháp khác, đánh đổi kỹ thuật - Trade-offs).
2. **Quy tắc vàng Author-Confirmed:**
    - Mọi ghi chú tự gõ hoặc do AI gợi ý đều ở trạng thái `DRAFT`.
   - **Chỉ khi chính tác giả bấm nút xác nhận** (`authorConfirmedAt != null`), ghi chú mới chuyển sang `CONFIRMED` và đủ điều kiện để đưa vào Hộp thư kiểm chứng tri thức.
3. **Định nghĩa Yêu cầu Tri thức (`knowledge_requirements`):** Đặt ra các tiêu chuẩn tài liệu tối thiểu cho từng module phần mềm.

---

## 2. Chi Tiết Schemas Mongoose (Database: `continuum_capture`)

### 2.1. `work_notes` (Ghi chú công việc chính)
```typescript
export interface IWorkNote {
  _id: Types.ObjectId;
  organizationId: Types.ObjectId;
  projectId: Types.ObjectId;
  teamId?: Types.ObjectId;
  authorUserId: Types.ObjectId;      // Logical Ref sang svc_iam.users._id
  
  // Liên kết ngữ cảnh công việc
  taskId?: Types.ObjectId;          // Optional logical Ref tới tasks._id; tối đa 1 task/Work Note
  gitCommitHash?: string;           // Mã băm Git commit liên quan
  
  title: string;
  whatDone: string;
  howSolved: string;
  whyThisWay: string;
  
  // Kiểm soát trạng thái xác nhận
  status: 'DRAFT' | 'CONFIRMED' | 'ARCHIVED';
  authorConfirmedAt?: Date;         // Điểm chặn bắt buộc
  
  tags: string[];                   // ["cache", "redis", "concurrency"]
  timeSpentMinutes?: number;
  
  // Liên kết vòng đời
  promotedToProposalId?: string;    // Logical Ref sang svc_lifecycle.knowledge_proposals
  
  createdAt: Date;
  updatedAt: Date;
}
```
* **Chỉ mục:**
  - `(organizationId, projectId, status, createdAt)`: `{ index: true }`
  - `(authorUserId, status, createdAt)`: `{ index: true }`
  - `(organizationId, projectId, taskId)`: `{ index: true }` khi Work Note có liên kết task.

`taskId` chỉ là tham chiếu tới task canonical trong MongoDB: một Work Note liên kết 0..1 task và một task có thể được tham chiếu bởi 0..N Work Note. `svc_capture` không sao chép title/status/assignee làm nguồn ghi task thứ hai; Task API xác thực task và quyền theo organization/project/team. Work Note vẫn có thể không liên kết task. Theo proposal, chỉ trạng thái `CONFIRMED` và nguồn qua ACL/eligibility mới đủ điều kiện lập chỉ mục SAG; draft không được index.

---

### 2.2. `work_note_versions` (Lịch sử chỉnh sửa ghi chú)
Lưu trữ ảnh chụp mỗi lần chỉnh sửa trước và sau khi xác nhận.

```typescript
export interface IWorkNoteVersion {
  _id: Types.ObjectId;
  workNoteId: Types.ObjectId;        // Ref sang work_notes._id
  versionNumber: number;
  title: string;
  whatDone: string;
  howSolved: string;
  whyThisWay: string;
  editedByUserId: Types.ObjectId;
  createdAt: Date;
}
```
* **Chỉ mục:**
  - `(workNoteId, versionNumber)`: `{ unique: true }`

---

### 2.3. `capture_drafts` (Bản thảo tự động lưu - Autosave Buffer)
Tránh mất dữ liệu khi lập trình viên đang gõ dở trên giao diện web.

```typescript
export interface ICaptureDraft {
  _id: Types.ObjectId;
  organizationId: Types.ObjectId;
  projectId: Types.ObjectId;
  userId: Types.ObjectId;
  contextKey: string;                // VD: "task_<taskId>" hoặc "scratchpad"
  draftContent: {
    title?: string;
    whatDone?: string;
    howSolved?: string;
    whyThisWay?: string;
    tags?: string[];
  };
  lastSavedAt: Date;
}
```
* **Chỉ mục & TTL:**
  - `(userId, contextKey)`: `{ unique: true }`
  - `lastSavedAt`: `{ expireAfterSeconds: 604800 }` (Tự dọn sau 7 ngày nếu không dùng)

---

### 2.4. `work_note_templates` (Mẫu ghi chú chuẩn hóa theo chuyên môn)
Giúp kỹ sư Frontend, Backend, DevOps có khung sườn gõ chuẩn ngay từ đầu.

```typescript
export interface IWorkNoteTemplate {
  _id: Types.ObjectId;
  organizationId: Types.ObjectId;
  projectId?: Types.ObjectId;
  name: string;                      // VD: "Mẫu ghi chú xử lý Bug Production"
  roleScope: 'FRONTEND' | 'BACKEND' | 'DEVOPS' | 'QA' | 'GENERAL';
  defaultWhatDonePrompt: string;
  defaultHowSolvedPrompt: string;
  defaultWhyThisWayPrompt: string;
  suggestedTags: string[];
  isDefault: boolean;
  createdAt: Date;
  updatedAt: Date;
}
```
* **Chỉ mục:**
  - `(organizationId, roleScope)`: `{ index: true }`

---

### 2.5. `knowledge_requirements` (Đặc tả yêu cầu tri thức bắt buộc)
Danh mục các chủ đề kỹ thuật mà một nhóm hoặc module bắt buộc phải có tài liệu.

```typescript
export interface IKnowledgeRequirement {
  _id: Types.ObjectId;
  organizationId: Types.ObjectId;
  projectId: Types.ObjectId;
  teamId?: Types.ObjectId;
  responsibilityCode?: string;       // Logical Ref sang svc_handover.responsibilities
  
  title: string;                     // VD: "Cơ chế xoay vòng Refresh Token an toàn"
  category: 'ARCHITECTURE' | 'DEPLOYMENT' | 'RUNBOOK' | 'SECURITY' | 'API_CONTRACT';
  priority: 'LOW' | 'MEDIUM' | 'HIGH' | 'CRITICAL';
  status: 'UNFULFILLED' | 'PARTIALLY_FULFILLED' | 'FULFILLED';
  
  fulfilledByKnowledgeObjectId?: string; // Logical Ref sang svc_lifecycle
  
  createdBy: Types.ObjectId;
  createdAt: Date;
  updatedAt: Date;
}
```
* **Chỉ mục:**
  - `(organizationId, projectId, status)`: `{ index: true }`
  - `(projectId, responsibilityCode)`: `{ index: true }`

---

### 2.6. `work_reports` — Siêu dữ liệu kiểm chứng AI (`provenance.aiVerification`) & đồng bộ SAG
Bên cạnh các trường báo cáo định kỳ hiện có (`organizationId`, `projectId`, `memberUserId`, `reportScope`, `frequency`, `periodStart`, `periodEnd`, `status`, `currentVersionNumber`, `provenance.knowledgeSync`), collection `work_reports` lưu bổ sung trường tùy chọn `provenance.aiVerification` làm tóm tắt gọn gắn với đúng phiên bản (`reportVersion`) và lần chạy hiện hành (`verificationId`):

```typescript
export interface IWorkReportAiVerificationSummary {
  verificationId?: string;           // ObjectId của lần chạy đang có hiệu lực trong work_report_ai_verifications
  reportVersion: number;             // Phải khớp currentVersionNumber của work_reports
  status:
    | 'PENDING'
    | 'COMPLETED'
    | 'BLOCKED_SENSITIVE_DATA'
    | 'EVIDENCE_UNAVAILABLE'
    | 'FAILED';
  overallVerdict: 'PENDING' | 'ALIGNED' | 'NEEDS_ATTENTION' | 'HIGH_DRIFT';
  mode?: 'LLM_HYBRID' | 'SYMBOLIC_FALLBACK';
  counts: {
    verified: number;
    statusConflict: number;
    hiddenBlocker: number;
    lowEvidence: number;
  };
  verifiedTaskIds: string[];         // Chỉ các Task ID thuộc claim VERIFIED
  queuedAt?: string;                 // ISO-8601
  completedAt?: string;              // ISO-8601
  errorCode?: string;                // VD: TASK_SERVICE_URL_NOT_CONFIGURED, TASK_EVIDENCE_HTTP_503, EVIDENCE_COLLECTION_FAILED
}
```
* **Ràng buộc nhất quán phiên bản:**
  - Mọi thao tác cập nhật kết thúc lần chạy lên `work_reports.provenance.aiVerification` đều có điều kiện nguyên tử khớp đồng thời `currentVersionNumber == reportVersion` và `provenance.aiVerification.verificationId == verificationId`, ngăn lần chạy cũ hoàn tất muộn ghi đè lên lần chạy mới hoặc phiên bản báo cáo mới.
  - `provenance.knowledgeSync` lưu bổ sung `verifiedTaskLinksHash` (SHA-256 rút gọn của tập `verifiedTaskIds` đã sắp xếp) để kiểm soát đồng bộ idempotent các liên kết `ATTACHED_TO_TASK` sang SAG.

---

### 2.7. `work_report_ai_verifications` (Kết quả kiểm chứng bằng chứng AI cho báo cáo định kỳ)
Lưu chi tiết từng lần chạy Drift & Contradiction Verification theo `(reportId, reportVersion)` phục vụ hiển thị đối chiếu cho tác giả/Leader/Manager và truy vết kiểm toán.

```typescript
export interface IWorkReportAiVerification {
  _id: Types.ObjectId;               // Chính là verificationId được tham chiếu từ work_reports.provenance.aiVerification
  organizationId: Types.ObjectId;
  projectId: Types.ObjectId;
  reportId: Types.ObjectId;          // Ref tới work_reports._id
  memberUserId: Types.ObjectId;      // Tác giả báo cáo
  reportVersion: number;             // Phiên bản báo cáo tại thời điểm kiểm chứng (>= 1)
  status:
    | 'PENDING'
    | 'COMPLETED'
    | 'BLOCKED_SENSITIVE_DATA'
    | 'EVIDENCE_UNAVAILABLE'
    | 'FAILED';
  overallVerdict: 'PENDING' | 'ALIGNED' | 'NEEDS_ATTENTION' | 'HIGH_DRIFT';
  mode?: 'LLM_HYBRID' | 'SYMBOLIC_FALLBACK';
  counts: {
    verified: number;
    statusConflict: number;
    hiddenBlocker: number;
    lowEvidence: number;
  };
  claims: Array<Record<string, unknown>>;         // Chi tiết từng mệnh đề & verdict
  hiddenBlockers: Array<Record<string, unknown>>; // Task BLOCKED/OVERDUE bị bỏ sót
  verifiedTaskIds: string[];
  evidenceSummary: Record<string, unknown>;
  embeddingBackend: 'REMOTE_API' | 'LOCAL_HASHED_NGRAM';
  security?: Record<string, unknown>;
  queuedAt?: Date;
  completedAt?: Date;
  errorCode?: string;
  createdAt: Date;
  updatedAt: Date;
}
```
* **Chỉ mục (2 additive non-unique indexes trong `CAPTURE_PERSISTENCE`):**
  - `work_report_ai_verifications_report_latest`: `{ organizationId: 1, projectId: 1, reportId: 1, createdAt: -1 }`
  - `work_report_ai_verifications_report_version`: `{ organizationId: 1, projectId: 1, reportId: 1, reportVersion: 1 }`

---

### 2.8. Vận hành Index cộng thêm, Lưu giữ dữ liệu & Rollback ứng dụng
1. **Triển khai index cộng thêm (Additive Index Rollout):**
   - `work_report_ai_verifications` là collection mới và cả 2 index đều là additive non-unique, không xung đột với dữ liệu cũ và không khóa ghi lên `work_reports`.
   - Môi trường production đặt `MONGODB_AUTO_INDEX=false`, do đó cần tạo trước 2 index đặt tên ở trên trên database `continuum_capture` (hoặc chạy bước khởi tạo index ứng dụng) trước khi bật lưu lượng vào các route `/ai/verification*` và `/ai/period-pulse*`.
   - `work_reports.provenance.aiVerification` là trường tùy chọn trong `provenance`; các bản ghi `work_reports` cũ không cần backfill.
2. **Lưu giữ dữ liệu (Data Retention):**
   - `work_report_ai_verifications` **không** đặt TTL tự xóa ngắn hạn (khác `capture_drafts` / `work_note_agent_drafts`) để giữ lịch sử kiểm chứng theo từng phiên bản báo cáo cho mục đích kiểm toán và giải trình review.
   - Mỗi lần chạy lại kiểm chứng chèn/cập nhật theo `_id = verificationId` riêng biệt; bản ghi cũ được giữ lại dưới dạng lịch sử còn API đọc và Period Pulse luôn lọc theo đúng `reportVersion` hiện tại và `verificationId` đang hiệu lực.
   - Việc dọn dẹp dài hạn tuân theo chính sách lưu trữ/xóa theo vòng đời Project hoặc Organization.
3. **Rollback ứng dụng (Application Rollback):**
   - Toàn bộ thay đổi schema đều tương thích ngược (additive collection + optional metadata trong `work_reports.provenance`).
   - Để rollback ứng dụng không downtime: tắt cờ `WORK_REPORT_AI_ENABLED=false` hoặc quay về image/release ứng dụng trước đó; các bản ghi `work_reports` và luồng duyệt/đồng bộ SAG cơ bản vẫn hoạt động bình thường.
   - Không drop collection `work_report_ai_verifications` hay xóa trường `provenance.aiVerification` khi rollback khẩn cấp; chỉ gỡ 2 index đã đặt tên (`work_report_ai_verifications_report_latest`, `work_report_ai_verifications_report_version`) sau khi xác nhận không còn bản triển khai nào đọc/ghi collection này.

---

## 3. Giao Tiếp Sự Kiện (Domain Events)

- **Sự kiện xuất bản (Published Events):**
  - `capture.note.confirmed`: Phát ra khi tác giả bấm xác nhận ghi chú. Payload chứa toàn văn What/How/Why. Consumer là `svc_lifecycle` để đưa vào Hộp thư kiểm chứng.
  - `capture.requirement.created`: Phát ra khi có yêu cầu tri thức mới được tạo.
  - `KNOWLEDGE_SOURCE_APPROVED` / `KNOWLEDGE_SOURCE_REPLACED` / `KNOWLEDGE_SOURCE_REVOKED` (qua Capture `outbox_events`): Đồng bộ tài liệu dự án, ghi chú và báo cáo định kỳ đã `APPROVED` sang SAG. Với `WORK_REPORT`, chỉ gắn `typed_links` (`ATTACHED_TO_TASK`) khi `provenance.aiVerification.status === 'COMPLETED'` và `reportVersion === version` đã duyệt; nếu kết quả kiểm chứng hợp lệ đến sau khi báo cáo đã duyệt ở cùng `version`, Capture phát sự kiện `KNOWLEDGE_SOURCE_REPLACED` (`reason: 'AI_VERIFICATION_TASK_LINKS_ENRICHED'`) được khử trùng lặp theo `(reportId, version, verifiedTaskLinksHash)` để cập nhật liên kết sang SAG một cách idempotent.
- **Task context:** Capture đọc task và bằng chứng báo cáo (`work-report-evidence`) qua Continuum Task contract (monolith) hoặc HTTP nội bộ tới `TASK_SERVICE_URL` (tách service) có kiểm tra quyền; không truy cập trực tiếp database `continuum_task` và không tiêu thụ sự kiện đồng bộ Jira.
