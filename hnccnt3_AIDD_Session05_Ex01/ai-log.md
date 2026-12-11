# Nhật ký giao việc

## 1. Bảng đối chiếu 5 quyết định thiết kế (`docs/design-decisions.md`)

| STT | Điều cần kiểm | Đang thấy (trước sửa) | Phải là (sau sửa) | Bằng chứng |
|---|---|---|---|---|
| 1 | Định dạng ngày và giờ | Ngày dạng `YYYY-MM-DD`, giờ dạng `09:00 - 10:00` (dấu `-` có khoảng trắng) | Ngày dạng `"Thứ Hai, 14/12"`, giờ dạng `"09:00–10:00"` (en-dash `–` không khoảng trắng) | `MyBookings.jsx` (`formatBookingDate`) |
| 2 | Kiểu danh sách | Bảng (`<table className="booking-table">`) | Danh sách thẻ (`<div className="booking-list">` với `<article className="booking-card">`) | `MyBookings.jsx` |
| 3 | Màu chính và bo góc nút | `.btn-cancel` màu `#1d4ed8` (xanh dương), `border-radius: 2px` | Màu chính `#b3121b` (`var(--primary)`), bo góc `8px` (`.btn-primary`) | `styles.css` |
| 4 | Xác nhận hủy lịch | Bấm `"Hủy"` gọi thẳng `cancelBooking(booking.id)` ngay lập tức, dễ lỡ tay mất lịch | Bấm `"Hủy"` hiện xác nhận ngay trên thẻ với nút `"Chắc chắn hủy"` và `"Quay lại"`, không dùng `confirm()` | `MyBookings.jsx` (`confirmingId`) |
| 5 | Trạng thái không có lịch | `<p>Không có dữ liệu.</p>`, không có nút điều hướng | `.empty-state` với lời nhắn `"Bạn chưa có lịch đặt phòng nào."` và nút `"Đặt phòng"` | `MyBookings.jsx` (`onBookRoom`) |

## 2. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đối chiếu kết quả của agent với 5 quyết định thiết kế trong `docs/design-decisions.md`, sửa đúng chỗ lệch ở màn "Lịch của tôi" (`ex01/app`). | Agent đối chiếu `MyBookings.jsx` và `styles.css` với 5 quyết định, lập bảng so sánh 5 dòng và sửa lại giao diện thẻ, định dạng ngày/giờ, màu `#b3121b` bo góc `8px`, xác nhận `"Chắc chắn hủy"` trên thẻ, và trạng thái rỗng có lời nhắn + nút `"Đặt phòng"`. | Kiểm tra trực tiếp mã nguồn `MyBookings.jsx`, `styles.css` và chạy `npm run build` thành công (0 lỗi). |

## 3. Giải thích nguyên nhân lệch và lý do chọn cách sửa

- **Lệch gì:**
  1. Dùng `<table>` thay vì danh sách thẻ.
  2. Hiển thị ngày thô `YYYY-MM-DD` và giờ dùng dấu `-` thay vì `"Thứ Hai, 14/12"` và `"09:00–10:00"`.
  3. Nút hủy dùng class `.btn-cancel` màu `#1d4ed8` bo góc `2px` thay vì `#b3121b` bo góc `8px`.
  4. Bấm `"Hủy"` xóa lịch ngay lập tức, không có bước xác nhận `"Chắc chắn hủy"` trên thẻ.
  5. Trạng thái rỗng chỉ hiện `"Không có dữ liệu."` mà thiếu nút `"Đặt phòng"`.
- **Vì sao agent trước làm lệch:** Agent được giao dựng màn `"Lịch của tôi"` trong một hội thoại mới nhưng không được chỉ rõ phải đọc `docs/design-decisions.md`, nên đã tự suy đoán theo mẫu bảng CRUD mặc định và tự thêm `.btn-cancel` màu xanh dương thay vì dùng hệ thống style có sẵn trong `styles.css`.
- **Vì sao chọn cách sửa này:**
  - Tái sử dụng toàn bộ các class đã được thiết kế sẵn trong `styles.css` (`.booking-list`, `.booking-card`, `.booking-card-main`, `.empty-state`, `.btn-primary`, `.btn-secondary`) và xóa `.booking-table`, `.btn-cancel` dư thừa để giao diện đồng bộ tuyệt đối với các màn khác.
  - Thêm hàm `formatBookingDate` để chuyển `YYYY-MM-DD` sang `"Thứ ..., DD/MM"` và dùng en-dash `–` cho khoảng giờ.
  - Dùng state `confirmingId` và `cancellingId` ngay trong từng thẻ để hiện nút `"Chắc chắn hủy"` / `"Quay lại"` (tránh dùng `window.confirm()` và tránh lỡ tay mất lịch).
  - Truyền prop `onBookRoom` từ `main.jsx` vào `MyBookings` để nút `"Đặt phòng"` ở trạng thái rỗng chuyển thẳng sang màn đặt phòng.
- **Phát hiện & kiểm lại:** Phát hiện bằng cách đối chiếu từng dòng của `docs/design-decisions.md` với `MyBookings.jsx` và `styles.css`. Sau khi sửa đã chạy `npm run build` thành công (0 lỗi).
