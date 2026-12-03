# ROADMAP: Xây dựng Bộ Template Báo Cáo & Tài Liệu Công Việc

> Tài liệu này tổng hợp đầy đủ bối cảnh, kết quả khảo sát open-source, kiến trúc đề xuất và lộ trình triển khai được chốt trong phiên làm việc ngày **2026-12-03**.

---

## 1. Bối cảnh & Yêu cầu cốt lõi

- **Vai trò chính:** Backend Leader kiêm Operation & Infra (nhẹ).
  - Không chỉ viết code feature/fix bug thông thường, mà thường xuyên xử lý điều tra lỗi production (RCA), vận hành/giám sát hệ thống (Runbook/How-to), thay đổi cấu hình/hạ tầng (migration, env, deploy, rollback) và ra quyết định kiến trúc (ADR/Tech Design).
- **Ngôn ngữ làm việc:** Đa ngôn ngữ.
  - **Quy tắc thiết kế:** Giữ **tên heading tiếng Anh chuẩn** (ví dụ `## Context`, `## Impact`, `## Rollback Plan`, `## Verification`), còn phần mô tả chi tiết cho phép viết Anh / Việt / Nhật... tùy dự án. Cách này giúp team đa ngôn ngữ đọc lướt cấu trúc ngay lập tức và giúp AI hiểu schema chính xác.
- **Thứ tự ưu tiên mục tiêu:**
  1. **Ưu tiên 1 — Chuẩn hóa cho cả team / công ty:** Đồng bộ quy chuẩn viết tài liệu giữa Git (PR/MR), Jira và Confluence.
  2. **Ưu tiên 2 — Cá nhân dùng nhanh, rõ ràng:** Gọn nhẹ, thực dụng, điền một PR hoặc ticket trong ~2–3 phút, không biến thành thủ tục rườm rà.
  3. **Ưu tiên 3 — Sẵn sàng cho AI / Automation:** Cấu trúc chặt chẽ để AI agent / LLM đọc trực tiếp làm schema sinh PR summary, Jira description và báo cáo Confluence.
- **Phạm vi tài liệu mục tiêu:**
  - **PR Summary** (GitHub / GitLab / Bitbucket)
  - **Jira Description** (Feature/Task, Bug/Incident, Infra/Ops Change)
  - **Confluence** (Điều tra/RCA/Postmortem, Hướng dẫn/Runbook, Thiết kế/ADR)

---

## 2. Kết quả khảo sát nguồn Open-Source (Tham khảo & Trích lọc)

> Nguyên tắc: Lấy phần tinh hoa từ các repo open-source uy tín bên dưới, kiểm tra bản xem trước (preview + ví dụ điền thật) rồi mới ghép vào repo này.

### 2.1. Bộ tổng hợp Engineering & Ops (All-in-one)

| Nguồn | Link | Điểm nổi bật & Phần dự kiến lấy |
| :--- | :--- | :--- |
| **Milkeles / software-doc-templates** *(MIT)* | https://github.com/Milkeles/software-doc-templates | Bộ khung cực kỳ bài bản theo vòng đời phần mềm (`general-swe/foundations/`, `platform-engineering/`, `user-documentation/`, `ai-assisted-development/`). Có hướng dẫn **doc nào nên đặt ở Git vs Wiki/Confluence** và doc nào có thể bỏ qua.<br>• Index tổng: https://github.com/Milkeles/software-doc-templates/blob/main/INDEX.md<br>• PR template: https://github.com/Milkeles/software-doc-templates/blob/main/general-swe/foundations/pull-request-template.md<br>• Bug report: https://github.com/Milkeles/software-doc-templates/blob/main/general-swe/foundations/bug-report.md<br>• Feature request: https://github.com/Milkeles/software-doc-templates/blob/main/general-swe/foundations/feature-request.md<br>• Runbook: https://github.com/Milkeles/software-doc-templates/blob/main/general-swe/foundations/runbook.md<br>• Incident postmortem: https://github.com/Milkeles/software-doc-templates/blob/main/general-swe/foundations/incident-postmortem.md<br>• ADR: https://github.com/Milkeles/software-doc-templates/blob/main/general-swe/foundations/architecture-decision-record.md |
| **linuxgoose / engineering-templates** | https://github.com/linuxgoose/engineering-templates | Nhỏ gọn, thực dụng cho đội BE/Ops: Feature Request, Bug Fix, Performance Optimisation, ADR, API Docs, Runbook/Ops Guide, Code Review Standards, Incident Postmortem, Capacity Planning. |

### 2.2. Nhóm PR Summary (GitHub / GitLab)

| Nguồn | Link | Điểm nổi bật & Phần dự kiến lấy |
| :--- | :--- | :--- |
| **stevemao / github-issue-templates** *(CC0)* | https://github.com/stevemao/github-issue-templates | Hơn 10 phong cách thực chiến (`simple`, `checklist`, `conversational`, `must-open-issue-before-pr`...). Dùng để chọn mức độ gọn nhẹ phù hợp cho team. |
| **devspace / awesome-github-templates** | https://github.com/devspace/awesome-github-templates | Danh sách tuyển chọn template từ các repo lớn (ví dụ `go-sql-driver/mysql`...) giúp tham khảo checklist test, migration và breaking changes cho BE. |
| **GitLab Description Templates** | https://gitlab.com/gitlab-org/gitlab/-/blob/master/doc/user/project/description_templates.md | Chuẩn `.gitlab/merge_request_templates/` (Default, Documentation, Deprecations, Removals...). Đặc biệt hữu ích cho **ưu tiên AI**: GitLab có chuẩn hướng dẫn AI agent đọc trực tiếp thư mục template này khi tạo MR description. |

### 2.3. Nhóm Jira Description (Task / Bug / Ops Change)

| Nguồn | Link | Điểm nổi bật & Phần dự kiến lấy |
| :--- | :--- | :--- |
| **Milkeles Bug & Feature templates** | https://github.com/Milkeles/software-doc-templates/blob/main/general-swe/foundations/bug-report.md<br>https://github.com/Milkeles/software-doc-templates/blob/main/general-swe/foundations/feature-request.md | Cấu trúc rõ ràng (Context, Reproduction, Expected vs Actual, Acceptance Criteria), dễ chuyển sang Jira hoặc Issue Form YAML và dễ cho AI parse. |
| **Jira Templates Library** | https://www.jira-templates.com/issues | Thư viện mẫu theo từng loại Jira issue: Bug, Epic, Story, Task, ITSM service request — tham khảo tốt cho các ticket vận hành/cấp quyền/đổi config. |
| **Atlassian Incident Handbook** | https://www.atlassian.com/incident-management/handbook/postmortems | Quy chuẩn liên kết Jira Incident với Confluence Postmortem (Severity, Impacted Services, Owner, Follow-up actions). |

### 2.4. Nhóm Confluence: Điều tra sự cố / RCA / Postmortem

| Nguồn | Link | Điểm nổi bật & Phần dự kiến lấy |
| :--- | :--- | :--- |
| **dastergon / postmortem-templates** *(CC0)* | https://github.com/dastergon/postmortem-templates | Tuyển tập template kinh điển từ **Google SRE book**, *The Practice of Cloud System Administration*, Elastic, Michael Kehoe... |
| **PagerDuty / incident-response-docs** | https://github.com/PagerDuty/incident-response-docs<br>https://github.com/PagerDuty/incident-response-docs/blob/master/docs/after/post_mortem_template.md | Quy trình phản ứng sự cố thực chiến, định nghĩa Severity (SEV-1..4) và mẫu postmortem không đổ lỗi (blameless). |
| **chranveer / sre-runbook-templates** | https://github.com/chranveer/sre-runbook-templates | Nhấn mạnh 2 thứ hay bị thiếu: **timeline có timestamp** (không viết văn xuôi) và **action items có owner + deadline**. |
| **Atlassian Confluence Official Templates** | https://www.atlassian.com/software/confluence/templates/incident-postmortem<br>https://www.atlassian.com/software/confluence/templates/itsm-post-incident-review | Blueprint gốc của Confluence giúp dễ map cấu trúc Markdown sang giao diện Confluence của công ty. |

### 2.5. Nhóm Confluence: Hướng dẫn / Runbook / Onboarding

| Nguồn | Link | Điểm nổi bật & Phần dự kiến lấy |
| :--- | :--- | :--- |
| **Diátaxis Documentation Framework** | https://diataxis.fr/<br>https://github.com/Milkeles/software-doc-templates/tree/main/general-swe/user-documentation | Phân loại tài liệu chuẩn thành 4 nhóm không bị lẫn lộn: **Tutorial**, **How-to guide**, **Reference**, **Explanation** (+ Troubleshooting guide). |
| **runbear-io / awesome-runbook** | https://github.com/runbear-io/awesome-runbook | Danh sách tổng hợp tài liệu, công cụ và ví dụ viết Runbook cho on-call/ops. |

### 2.6. Nhóm Confluence / Git: Quyết định kỹ thuật & Kiến trúc (ADR / Tech Design)

| Nguồn | Link | Điểm nổi bật & Phần dự kiến lấy |
| :--- | :--- | :--- |
| **architecture-decision-record / architecture-decision-record** | https://github.com/architecture-decision-record/architecture-decision-record<br>Bản dịch Tiếng Việt (`vi-001`): https://github.com/architecture-decision-record/architecture-decision-record/tree/main/locales/vi-001 | Chuẩn mực phổ biến nhất về ADR (MADR, Nygard...), có sẵn đa ngôn ngữ (`en-001`, `vi-001`) và thư mục `skills/` hỗ trợ AI agent viết & review ADR. |

---

## 3. Kiến trúc Repo mục tiêu

```text
engineering-work-templates/
├── README.md                             # Tổng quan, quy ước đa ngôn ngữ, hướng dẫn chọn mẫu
├── ROADMAP.md                            # Lộ trình triển khai (file này)
├── pr/
│   ├── pull_request_default.md           # PR chuẩn cho feature/bugfix BE
│   └── pull_request_infra_migration.md   # PR có DB migration / infra / config change / rollback
├── jira/
│   ├── task_feature.md                   # Jira Story / Task cho Backend
│   ├── bug_incident.md                   # Jira Bug / Production Incident
│   └── infra_change_request.md           # Jira Ops/Infra Change (có Impact & Rollback Plan)
├── confluence/
│   ├── investigation_rca.md              # Điều tra lỗi & Postmortem (Timeline, Root Cause, Action Items)
│   ├── runbook_howto.md                  # Hướng dẫn vận hành / xử lý sự cố (3am checklist)
│   └── adr_tech_design.md                # Quyết định kỹ thuật / thiết kế BE & Infra
├── examples/                             # Bộ ví dụ đã điền sẵn (BE + Ops) để review & làm few-shot cho AI
└── ai/                                   # Prompt mẫu / Agent instructions ép AI xuất đúng schema trên
```

---

## 4. Lộ trình thực hiện (Execution Roadmap)

### Phase 1 — Khởi tạo Repo & Roadmap (Hoàn thành hôm nay)
- [x] Khảo sát và tổng hợp danh sách nguồn open-source uy tín theo vai trò BE Leader + Ops/Infra (nhẹ).
- [x] Chốt thứ tự ưu tiên `(1) Team -> (2) Cá nhân -> (3) AI` và quy tắc đa ngôn ngữ (heading EN, nội dung linh hoạt).
- [x] Tạo GitHub repo `dotranghoang/engineering-work-templates` và push `README.md` + `ROADMAP.md`.

### Phase 2 — Xem trước (Preview) & Tinh gọn 6–8 Template cốt lõi (Làm tiếp ở công ty)
- [ ] Đọc nội dung gốc từng template từ các link ở Mục 2 và so sánh trực tiếp (ví dụ: PR của Milkeles vs GitLab; Postmortem của Google SRE vs PagerDuty vs `chranveer`).
- [ ] Xem trước bản nháp ngay trong repo (chỉ giữ các trường thật sự cần thiết để dev không ngại điền).
- [ ] Chốt bộ template cho 3 thư mục `pr/`, `jira/`, `confluence/`.

### Phase 3 — Kiểm chứng bằng Ví dụ thực tế (`examples/`)
- [ ] Điền thử 1 bộ dữ liệu thật theo công việc thực tế tại công ty:
  - 1 PR có thay đổi DB migration / env config.
  - 1 Jira Bug / Incident production.
  - 1 Confluence Investigation / RCA.
  - 1 Confluence Runbook / How-to cho Ops.
- [ ] Tinh chỉnh lại template dựa trên trải nghiệm viết và đọc thực tế.

### Phase 4 — Đóng gói cho AI & Rollout cho Team (`ai/`)
- [ ] Viết prompt / rule mẫu (`ai/`) để AI assistant (Copilot, Claude, Cursor, Antigravity...) tự sinh nháp PR Summary, Jira Description, RCA từ git diff / log / ghi chú thô.
- [ ] Áp dụng thử `.github/PULL_REQUEST_TEMPLATE.md` (hoặc `.gitlab/merge_request_templates/`) vào 1–2 repo backend của team trong 1–2 tuần, lấy feedback và chuẩn hóa toàn team.

---

## 5. Checklist nhanh cho ngày mai lên công ty

1. `git clone https://github.com/dotranghoang/engineering-work-templates.git`
2. Rà lại các link trong **Mục 2** và chọn trước **1–2 mẫu muốn xem trước & ghép đầu tiên** (gợi ý: bắt đầu từ `pr/pull_request_default.md` và `confluence/investigation_rca.md`).
3. Đối chiếu với quy trình Git (GitHub/GitLab/Bitbucket), Jira fields và Confluence spaces đang dùng tại công ty để điều chỉnh trường cho khớp.
