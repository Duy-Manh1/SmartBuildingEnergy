# Project Charter (bản nháp)
- **Tên nhóm:** Nhóm 3.
- **Tên dự án:** Hệ thống giám sát và tối ưu điện năng tòa nhà
- **Repository:** https://github.com/Duy-Manh1/SmartBuildingEnergy
- **Trưởng nhóm:** BUI DUY MANH
- **Thời gian:** 31/12/2026 đến [Ngày kết thúc]

## Bối cảnh và mục tiêu

Dự án giải quyết vấn đề khó theo dõi điện năng theo khu vực, thiết bị và chậm phát hiện lãng phí, phục vụ ban quản lý và đội kỹ thuật tòa nhà.

- Hiển thị điện năng tiêu thụ theo khu vực gần thời gian thực (đề xuất: trễ dưới 1 phút).
- Cảnh báo bất thường và gợi ý tiết kiệm (đề xuất: giảm 10% điện năng ở khu vực thử nghiệm).

## Phạm vi

- **Trong phạm vi:** thu thập dữ liệu (thật hoặc mô phỏng), lưu trữ, dashboard, cảnh báo, báo cáo, gợi ý tối ưu.
- **Ngoài phạm vi:** tự động điều khiển thiết bị, tính hóa đơn chính thức, triển khai nhiều tòa nhà.

## Vai trò và trách nhiệm

| Vai trò | Người phụ trách | Trách nhiệm |
|---|---|---|
| Product Owner | NGUYEN TIEN DAT | Quản lý yêu cầu, xác định chức năng, ưu tiên công việc |
| Scrum Master | PHAM HAI HIEU | Quản lý tiến độ, tổ chức họp, theo dõi Kanban |
| Tech Lead | NGUYEN THANH TIEN | Thiết kế kiến trúc, database, quản lý chất lượng code |
| DevOps | BUI DUY MANH | Quản lý GitHub, Git Flow, CI/CD, triển khai hệ thống |
| QA | PHAN VIET TUNG | Kiểm thử chức năng, viết test case, báo cáo lỗi |

Cả 5 thành viên đều tham gia lập trình.

## Cột mốc

| Cột mốc | Sản phẩm bàn giao | Hạn |
|---|---|---|
| M1: Phân tích, thiết kế | Yêu cầu, kiến trúc, mô hình dữ liệu, bản vẽ dashboard | [Ngày] |
| M2: Phiên bản chạy được | Thu thập, lưu trữ, dashboard cơ bản | [Ngày] |
| M3: Hoàn thiện | Cảnh báo, gợi ý, báo cáo, kiểm thử, tài liệu | [Ngày] |

## Rủi ro

| Rủi ro | Cách xử lý |
|---|---|
| Trễ tiến độ | Chia nhỏ công việc, rà soát hằng tuần |
| Xung đột mã | Làm trên nhánh riêng, merge thường xuyên |
| Thiếu người | Mỗi phần việc có người dự phòng |
| Chưa có thiết bị đo thật | Dùng dữ liệu mô phỏng hoặc công khai trước |
| Dữ liệu cảm biến thiếu hoặc sai | Kiểm tra đầu vào, cảnh báo khi mất kết nối |

## Quy tắc làm việc

- Mỗi công việc là một issue, có người phụ trách.
- Không push thẳng vào `main` và `develop`; tạo nhánh từ `develop` và merge qua pull request, ít nhất 1 người duyệt.
- Ghi `Closes #số-issue` trong mô tả pull request.
- Họp 2 LẦN/ TUẦN qua DISCORD.

## Tiêu chí hoàn thành

Mã đã được duyệt và merge, kiểm thử đạt, tài liệu đã cập nhật, issue đã đóng.
