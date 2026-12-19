# Thực hành 5.3 — Quản lý yêu cầu với GitHub Issues & Projects (Dự án TMS)

> **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331) — ICTU  
> **Vai trò thực hiện:** RE Lead kiêm DevOps Engineer  
> **Ngày hoàn thành:** 19/12/2026  

---

## 1. Liên kết chính

| Thành phần | URL |
|------------|-----|
| **Repository (Public)** | https://github.com/minesan2297/tms-requirements |
| **Kanban Board (GitHub Project v2 — Public)** | https://github.com/users/minesan2297/projects/1 |
| **Project Workflows (Built-in Automation)** | https://github.com/users/minesan2297/projects/1/workflows |
| **Wiki — Traceability Matrix** | https://github.com/minesan2297/tms-requirements/wiki/Traceability |
| **Wiki — Home** | https://github.com/minesan2297/tms-requirements/wiki |
| **Issue Templates** | https://github.com/minesan2297/tms-requirements/issues/new/choose |
| **Pull Request Demo (`Closes #3`)** | https://github.com/minesan2297/tms-requirements/pull/10 |
| **GitHub Actions — Check Traceability (PASS: 3/3 UC hợp lệ)** | https://github.com/minesan2297/tms-requirements/actions/runs/50432303534 |
| **GitHub Actions — Auto-label new issues (Test `#11` PASSED)** | https://github.com/minesan2297/tms-requirements/actions/runs/50434579984 |
| **GitHub Actions — Check Traceability (Test bắt lỗi thiếu `FEAT ID:`)** | https://github.com/minesan2297/tms-requirements/actions/runs/50434675972 |

---

## 2. Bảng ánh xạ REQ ID ↔ Số Issue

| REQ ID | Số Issue | Loại | Tiêu đề | Milestone | Labels chính | Trạng thái Issue | Cột Kanban |
|--------|----------|------|---------|-----------|--------------|------------------|------------|
| **UC-DK-01** | [#1](https://github.com/minesan2297/tms-requirements/issues/1) | UC | `[UC-DK-01] Đăng ký môn học` | Phase 1 — MVP | `use-case`, `NEED-01`, `P0-Critical`, `ready-for-dev` | OPEN | Specified |
| **UC-DK-02** | [#2](https://github.com/minesan2297/tms-requirements/issues/2) | UC | `[UC-DK-02] Hủy đăng ký môn học` | Phase 1 — MVP | `use-case`, `NEED-01`, `P1-High`, `ready-for-dev` | OPEN | Specified |
| **UC-DK-03** | [#3](https://github.com/minesan2297/tms-requirements/issues/3) | UC | `[UC-DK-03] Xem lịch sử đăng ký` | Phase 2 — Enhanced | `use-case`, `NEED-01`, `P2-Medium`, `ready-for-dev` | **CLOSED** (PR #10) | Done |
| **SUPL-P-01** | [#4](https://github.com/minesan2297/tms-requirements/issues/4) | SUPL | `[SUPL-P-01] Hiệu năng — Phản hồi <= 2s với 5.000 CCU` | Phase 1 — MVP | `non-functional`, `FURPS-P`, `NEED-01`, `P0-Critical`, `ready-for-dev` | OPEN | Specified |
| **FEAT-01** | [#5](https://github.com/minesan2297/tms-requirements/issues/5) | FEAT | `[FEAT-01] Đăng ký môn học trực tuyến` | Phase 1 — MVP | `feature`, `NEED-01`, `P0-Critical`, `ready-for-dev` | OPEN | Specified |
| **FEAT-02** | [#6](https://github.com/minesan2297/tms-requirements/issues/6) | FEAT | `[FEAT-02] Xếp thời khóa biểu tự động` | Phase 1 — MVP | `feature`, `NEED-01`, `P1-High`, `needs-analysis` | OPEN | In Analysis |
| **FEAT-04** | [#7](https://github.com/minesan2297/tms-requirements/issues/7) | FEAT | `[FEAT-04] Quản lý danh mục môn học` | Phase 1 — MVP | `feature`, `NEED-01`, `P0-Critical`, `ready-for-dev` | OPEN | Specified |
| **NEED-01** | [#8](https://github.com/minesan2297/tms-requirements/issues/8) | NEED | `[NEED-01] Tự động hóa đăng ký môn học` | Phase 1 — MVP | `feature`, `NEED-01`, `P0-Critical` | OPEN | Backlog |
| **NEED-02** | [#9](https://github.com/minesan2297/tms-requirements/issues/9) | NEED | `[NEED-02] Minh bạch thông tin đào tạo` | Phase 2 — Enhanced | `feature`, `NEED-02`, `P1-High`, `needs-analysis` | OPEN | In Analysis |

---

## 3. Thống kê Kanban Board & Trạng thái `blocked`

Tổng số issue trên board **TMS — Requirement Tracker**: **9 / 9 issues**

| Cột Kanban (thứ tự) | Số lượng | Danh sách Issue |
|---------------------|----------|-----------------|
| 1. **Backlog** | 1 | `#8` (NEED-01) |
| 2. **In Analysis** | 2 | `#6` (FEAT-02), `#9` (NEED-02) |
| 3. **Specified** | 5 | `#1` (UC-DK-01), `#2` (UC-DK-02), `#4` (SUPL-P-01), `#5` (FEAT-01), `#7` (FEAT-04) |
| 4. **In Development** | 0 | *(trống)* |
| 5. **In Review** | 0 | *(trống)* |
| 6. **Done** | 1 | `#3` (UC-DK-03 — CLOSED qua PR #10) |

- **Số issue đang có label `blocked`:** **0**
- **Cách nhận biết issue sẵn sàng cho developer:** các issue nằm ở cột **Specified** và/hoặc có label `ready-for-dev` (`#1`, `#2`, `#4`, `#5`, `#7`).

---

## 4. Kết quả nghiệm thu 8 mục

| # | Hạng mục nghiệm thu | Trạng thái | Bằng chứng kiểm chứng |
|---|---------------------|------------|----------------------|
| 1 | 4 Issue Templates + `config.yml` | ✅ | `.github/ISSUE_TEMPLATE/` có đủ `feature-request.md`, `user-story.md`, `bug-report.md`, `change-request.md`, `config.yml` (`blank_issues_enabled: false`, 3 `contact_links`) |
| 2 | Bộ Labels đầy đủ (Loại, NEED, Ưu tiên, Trạng thái, FURPS+) | ✅ | Đủ **21 labels** đúng mã màu và mô tả tiếng Việt; đã xóa 9 label mặc định không dùng |
| 3 | 3 Milestones cho 3 phase của TMS | ✅ | `Phase 1 — MVP` (2027-04-30), `Phase 2 — Enhanced` (2027-08-31), `Phase 3 — Advanced` (2027-12-31) |
| 4 | ≥ 8 Issues (2 NEED, 3 FEAT, 3 UC) + 1 SUPL | ✅ | **9 issues** (`#1`–`#9`): 2 NEED, 3 FEAT, 3 UC, 1 SUPL đúng template |
| 5 | Project Kanban 6 cột, mọi issue đã vào board | ✅ | **TMS — Requirement Tracker** (`projects/1`), View 1 layout **Board**, 6 cột đúng thứ tự, **9/9 issues** trên board |
| 6 | Built-in Automation (`auto-add use-case`, `closed → Done`, ...) | ✅ | Đã bật: Auto-add (`is:issue label:use-case` — đã kiểm chứng thực tế khi tạo `#11` tự vào board), Item added → `Backlog`, Item closed → `Done`, PR merged → `In Review`, Item reopened → `In Analysis` |
| 7 | Traceability (task list ở FEAT, mention FEAT ở UC, PR demo, Wiki) | ✅ | `FEAT-01 (#5)` & `NEED-01 (#8)` có Task List; 3/3 UC có `FEAT ID: FEAT-01`; PR #10 (`Closes #3`) merged & đóng `#3`; Wiki [`Traceability`](https://github.com/minesan2297/tms-requirements/wiki/Traceability) đã chuẩn hóa cột `Sprint` |
| 8 | Workflow `Check Traceability` & `Auto-label` chạy thành công | ✅ | `Check Traceability` pass 3/3 UC ([`50432303534`](https://github.com/minesan2297/tms-requirements/actions/runs/50432303534)); `Auto-label new issues` tự gắn `needs-analysis` cho `#11` ([`50434579984`](https://github.com/minesan2297/tms-requirements/actions/runs/50434579984)); `Check Traceability` bắt đúng GAP thiếu `FEAT ID:` ở `UC #11` ([`50434675972`](https://github.com/minesan2297/tms-requirements/actions/runs/50434675972)). Issue tạm `#11` đã được xóa sạch sau kiểm thử. |

---

## 5. Các lỗi đã gặp và cách xử lý

1. **PowerShell 5.1 `Get-Content -Raw` kèm ETS properties khi gọi `ConvertTo-Json`:**
   - *Biểu hiện:* Lần tạo issues đầu tiên trả HTTP 422 vì trường `body` bị serialize thành JSON object chứa `PSPath`, `PSParentPath`,...
   - *Xử lý:* Đọc file bằng `[System.IO.File]::ReadAllText($path, [System.Text.Encoding]::UTF8)` và ép kiểu `[string]` trước khi gọi `ConvertTo-Json`. Tạo lại đủ `#1`–`#9` thành công 100%.
2. **Thiếu scope `project` / `read:project` ở `gh` CLI và chưa đăng nhập GitHub ở browser pane:**
   - *Biểu hiện:* `gh project create` báo thiếu scope `[project read:project]`; browser agent bị chuyển hướng chưa đăng nhập.
   - *Xử lý:* Thực hiện trước toàn bộ các bước không phụ thuộc Project (Issues, GitHub Actions, PR #10), sau đó yêu cầu người dùng chạy `gh auth refresh -h github.com -s project,workflow` và đăng nhập browser pane rồi tiếp tục hoàn tất Bước 6, 7.1, 8.2.
3. **GitHub Wiki chưa được khởi tạo (`Repository not found` khi `git clone .wiki.git`):**
   - *Biểu hiện:* GitHub không tạo sẵn git repo cho Wiki cho tới khi có trang đầu tiên tạo qua giao diện web.
   - *Xử lý:* Dùng browser agent tạo trang `Home` đầu tiên, sau đó clone `tms-requirements.wiki.git` và push nội dung `Home.md` + `Traceability.md` tiếng Việt chuẩn UTF-8.
4. **PowerShell `2>&1` với `git push`:**
   - *Biểu hiện:* Git xuất progress ra stderr khiến PowerShell đánh dấu `NativeCommandError` dù push thành công.
   - *Xử lý:* Xác nhận bằng `gh workflow list` và `git log`/remote commit hash.

5. **Chỉnh sửa & kiểm thử hoàn thiện sau rà soát:**
   - Gỡ label `in-progress` khỏi issue `#8` (`NEED-01`) để nhất quán với cột `Backlog`.
   - Chuyển Project `#1` sang **Public** (`gh project edit 1 --visibility PUBLIC`).
   - Kiểm thử end-to-end bằng issue tạm `#11` (`use-case`, cố tình bỏ `FEAT ID:`): xác nhận cả **Auto-add to project**, **Auto-label new issues** (run `50434579984`), và **Check Traceability** bắt lỗi GAP (run `50434675972`). Lưu ý lần đầu `#11` có ghi chữ `"FEAT ID:"` trong câu chú thích nên regex khớp trúng — đã xóa chuỗi đó và chạy lại để có log bằng chứng chính xác trước khi xóa hẳn `#11`.
   - Chuẩn hóa định dạng cột `Sprint` trên Wiki `Traceability` (`Sprint 0/1/2 (Phase ...)`).

---

## 6. Ảnh minh họa kết quả thực hành

### 1. Kanban Board 6 cột (Project Public)
![Kanban Board 6 cột](screenshots/01-kanban-board.png)

### 2. Project Workflows — `Auto-add to project`
![Auto-add to project](screenshots/02-project-workflows.png)

### 3. Wiki — Traceability Matrix
![Traceability Matrix](screenshots/03-wiki-traceability.png)

### 4. GitHub Actions — Tất cả workflow runs
![GitHub Actions runs](screenshots/04-github-actions.png)

### 5. Danh sách Issues (8 open, `#8` đã gỡ `in-progress`)
![Issues List](screenshots/05-issues-list.png)

### 6. Log `Check Traceability` phát hiện UC thiếu `FEAT ID:` (`UC #11`)
![Check Traceability gap log](screenshots/06-check-traceability-gap-log.png)

### 7. Project Workflows — `Item closed → Done`
![Item closed workflow](screenshots/07-workflow-item-closed.png)

### 8. Project Workflows — `Pull request merged → In Review`
![Pull request merged workflow](screenshots/08-workflow-pr-merged.png)

> *(Tất cả 8/8 mục thực hành đã hoàn tất. Tùy chọn: có thể bật GitHub Discussions trong Settings của repository nếu muốn sử dụng liên kết Discussions trong `.github/ISSUE_TEMPLATE/config.yml`.)*
