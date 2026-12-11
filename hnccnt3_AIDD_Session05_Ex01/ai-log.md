# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đối chiếu kết quả của agent với 5 quyết định thiết kế trong `docs/design-decisions.md`, sửa đúng chỗ lệch ở màn "Lịch của tôi" (`ex01/app`). | Agent đối chiếu `MyBookings.jsx` và `styles.css` với 5 quyết định, liệt kê bảng so sánh 5 điểm lệch và sửa lại giao diện thẻ, định dạng ngày/giờ, màu `#b3121b` bo góc `8px`, xác nhận `"Chắc chắn hủy"` trên thẻ, và trạng thái rỗng có lời nhắn + nút `"Đặt phòng"`. | Kiểm tra trực tiếp mã nguồn `MyBookings.jsx`, `styles.css` và chạy `npm run build` thành công (0 lỗi). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ lệch sau khi sửa mã nguồn; tuy nhiên chưa tự động chụp được ảnh màn hình `evidence/` do Chrome chưa bật remote debugging (`DevToolsActivePort`).
- Phát hiện bằng cách nào: Khi gọi `browser` subagent để mở `http://localhost:5190/` và chụp ảnh, hệ thống báo lỗi `DevToolsActivePort` không tồn tại.
- Đã xử lý và kiểm lại ra sao: Đã chạy `npm run build` để xác nhận build sạch và khởi chạy cả backend (`http://localhost:5191`) lẫn frontend (`http://localhost:5190`) sẵn sàng để kiểm tra và chụp ảnh bổ sung vào `evidence/`.
