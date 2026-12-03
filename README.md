# Engineering & Ops Work Templates

Bộ khung chuẩn hóa tài liệu và báo cáo công việc cho **Backend Leader kiêm Operation & Infra (nhẹ)**, hỗ trợ môi trường làm việc **đa ngôn ngữ** và sẵn sàng cho **AI / Automation**.

## Mục tiêu ưu tiên

1. **Chuẩn hóa quy trình cho team / công ty** (Git PR/MR, Jira, Confluence).
2. **Cá nhân sử dụng nhanh, rõ ràng** trong công việc hằng ngày.
3. **Đủ chuẩn cấu trúc cho AI / Agent** tự động sinh nháp hoặc kiểm tra chất lượng tài liệu.

## Quy ước chung

- **Heading chuẩn tiếng Anh:** Giữ tên các mục chính (`## Context`, `## Root Cause`, `## Rollback Plan`, `## Verification`, v.v.) bằng tiếng Anh để đồng bộ giữa các ngôn ngữ và giúp AI/script parse chính xác.
- **Nội dung đa ngôn ngữ:** Nội dung bên dưới mỗi mục viết bằng tiếng Anh, tiếng Việt hoặc ngôn ngữ dự án yêu cầu.
- **Single Source of Truth:** Lưu toàn bộ template dạng Markdown/YAML trong repo này trước khi đưa lên Jira/Confluence hoặc nhúng vào `.github/` / `.gitlab/` của các repo sản phẩm.

## Xem lộ trình & danh sách nguồn Open-Source

Xem chi tiết toàn bộ kế hoạch, lý do lựa chọn, danh sách link open-source tham khảo và checklist tiếp theo tại:

- [`ROADMAP.md`](./ROADMAP.md)

## Cấu trúc dự kiến

```text
engineering-work-templates/
├── README.md
├── ROADMAP.md
├── pr/             # PR / Merge Request templates
├── jira/           # Jira Description templates (Feature/Task, Bug, Infra Change)
├── confluence/     # Confluence templates (Investigation/RCA, Runbook/How-to, ADR/Design)
├── examples/       # Ví dụ thực tế đã điền sẵn (BE + Ops)
└── ai/             # System prompts & rules cho AI agents
```
