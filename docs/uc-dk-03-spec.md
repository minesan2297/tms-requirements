# Đặc tả triển khai UC-DK-03: Xem lịch sử đăng ký môn học

- **Use Case:** UC-DK-03 (#3)
- **Tính năng cha (FEAT):** FEAT-01 — Đăng ký môn học trực tuyến (#5)
- **Nhu cầu nghiệp vụ (NEED):** NEED-01 (#8), NEED-02 (#9)
- **Milestone:** Phase 2 — Enhanced

## Tóm tắt luồng xử lý
1. Sinh viên đăng nhập vào cổng TMS và chọn mục **Lịch sử đăng ký môn học**.
2. Hệ thống truy vấn bảng `registration_audit_logs` theo `student_id` và học kỳ hiện tại (mặc định sắp xếp mới nhất trước).
3. Hỗ trợ bộ lọc theo `semester_id`, `academic_year` và `status` (`REGISTERED`, `CANCELLED`, `WAITLISTED`).
4. Cung cấp nút **Xuất PDF** tạo biên bản đối soát cho sinh viên (ghi log tải về).

## API dự kiến
- `GET /api/v1/registrations/history?semesterId=&year=&status=&page=1&size=20`
- `GET /api/v1/registrations/history/export?semesterId=` (Content-Type: `application/pdf`)

## Tiêu chí hoàn thành (Checklist)
- [x] Thiết kế cấu trúc dữ liệu và API tra cứu lịch sử đăng ký
- [x] Định nghĩa bộ lọc học kỳ, năm học và trạng thái
- [x] Ghi nhận yêu cầu phi chức năng (responsive, lưu trữ ≥ 5 năm)
