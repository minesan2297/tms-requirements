# TMS — Hệ thống Quản lý Đào tạo (ICTU)

> Repository quản lý yêu cầu (Requirements Management) cho dự án **Hệ thống Quản lý Đào tạo (TMS)** — Trường Đại học Công nghệ Thông tin và Truyền thông (ICTU), thực hành mục **5.3 Quản lý yêu cầu với GitHub Issues & Projects**.

## Thông tin dự án

- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)
- **Thời gian dự kiến:** 12 tháng (3 Phase: MVP, Enhanced, Advanced)
- **Team:** 12 người
  - 3 Business Analyst (BA)
  - 5 Developer (Dev)
  - 2 Quality Assurance (QA)
  - 1 Product Owner (PO)
  - 1 Requirements Engineering Lead (RE Lead)
- **Mô hình phát triển:** Hybrid (upfront planning + Agile/Scrum)

## Cấu trúc quản lý yêu cầu

### Phân cấp yêu cầu

| Tầng | Mô tả | Cách biểu diễn trên GitHub |
|------|-------|----------------------------|
| **NEED** | Nhu cầu nghiệp vụ cấp cao | Milestone + label `NEED-xx` + Epic issue |
| **FEAT** | Tính năng sản phẩm | Label `feature` + Epic issue (chứa Task List tới các UC con) |
| **UC** | Ca sử dụng (Use Case) | Issue với label `use-case` (template User Story) |
| **SUPL** | Yêu cầu phi chức năng | Issue với label `non-functional` + label `FURPS-*` |

### Bảng trạng thái cột GitHub Projects

| Cột Projects | Ý nghĩa |
|--------------|---------|
| **Backlog** | Yêu cầu đã được ghi nhận nhưng chưa được ưu tiên cho sprint/phase hiện tại |
| **In Analysis** | BA đang phân tích, làm rõ nghiệp vụ và viết acceptance criteria |
| **Specified** | Đã đặc tả đầy đủ acceptance criteria, sẵn sàng cho developer (Ready for Dev) |
| **In Development** | Developer đang triển khai code (có branch/PR liên kết) |
| **In Review** | QA đang kiểm thử, PR đang được review |
| **Done** | Đã hoàn thành, đã merge và đã xác minh |

### Quy tắc Traceability

- Mỗi **Epic FEAT** có task list (`- [ ] #N UC-xx: ...`) liên kết đến tất cả các **UC** con.
- Mỗi **UC** issue ghi rõ `FEAT ID: FEAT-xx`, mention issue FEAT cha (`#N`) và NEED liên quan (`#N`).
- Mỗi **SUPL** issue ghi rõ các FEAT/UC chịu tác động và phân loại theo **FURPS+**.
- Mỗi **Pull Request (PR)** phải mention ít nhất 1 issue (ví dụ: `Closes #3`, `Refs #5`).
- Ma trận truy vết tổng hợp (**NEED → FEAT → UC → SUPL**) được duy trì trên GitHub Wiki và kiểm tra định kỳ hàng tuần bằng GitHub Actions (`Check Traceability`).

### Liên kết nhanh

- **Kanban Board:** [TMS — Requirement Tracker](https://github.com/users/minesan2297/projects/1)
- **Issue Templates:** [Tạo Issue mới](https://github.com/minesan2297/tms-requirements/issues/new/choose)
- **Traceability Matrix (Wiki):** [Traceability Matrix](https://github.com/minesan2297/tms-requirements/wiki/Traceability)
- **Danh sách Milestones:** [Milestones](https://github.com/minesan2297/tms-requirements/milestones)
- **Danh sách Labels:** [Labels](https://github.com/minesan2297/tms-requirements/labels)
- **Tổng hợp kết quả thực hành 5.3:** [PRACTICE_REPORT.md](PRACTICE_REPORT.md)
- **Ảnh minh họa kết quả:** [screenshots/](screenshots/)
