# Quy ước dự án

Tài liệu này quy định các yêu cầu kỹ thuật bắt buộc và có thể kiểm chứng cho chức năng đặt và hủy lịch phòng họp trong `ex02/app`.

## 1. Quy tắc dữ liệu khi hủy lịch (`server/db.js`)

- **Không xóa dòng dữ liệu**: Khi hủy lịch đặt phòng, tuyệt đối không dùng `DELETE FROM bookings`. Phải giữ nguyên bản ghi trong bảng `bookings` để phục vụ đối soát và kiểm tra qua `npm run show:bookings`.
- **Cột `cancelled_at`**: Bảng `bookings` phải có cột `cancelled_at TEXT` (mặc định `NULL` khi tạo mới).
  - Khi khởi động (`server/db.js`), nếu file `server/data.db` đã tồn tại từ trước và chưa có cột `cancelled_at` (kiểm tra bằng `PRAGMA table_info(bookings)`), phải tự động chạy `ALTER TABLE bookings ADD COLUMN cancelled_at TEXT` để không làm mất dữ liệu cũ.
- **Giá trị khi hủy**: Khi hủy một lịch, cập nhật `cancelled_at` thành chuỗi thời gian ISO 8601 tại thời điểm hủy (ví dụ `new Date().toISOString()`).

## 2. Quy tắc API (`server/index.js`)

- **Endpoint hủy lịch**: Sử dụng `PATCH /api/bookings/:id/cancel` (không dùng `DELETE /api/bookings/:id` cho luồng hủy lịch).
  - Nếu `id` không tồn tại trong bảng `bookings`: trả về HTTP `404` với JSON `{error: 'Không tìm thấy'}`.
  - Nếu lịch đã có `cancelled_at IS NOT NULL`: trả về HTTP `409` với JSON `{error: 'Lịch đã được hủy trước đó'}`.
  - Nếu hợp lệ: cập nhật `cancelled_at = ?` cho bản ghi `id` đó và trả về HTTP `200` với JSON `{ok: true, cancelledAt}`.
- **Lấy danh sách lịch (`GET /api/bookings`)**:
  - Chỉ trả về các lịch chưa bị hủy (`WHERE b.cancelled_at IS NULL`, kết hợp `AND b.owner = ?` khi có query parameter `owner`).
  - Lịch đã có `cancelled_at` không được xuất hiện trong kết quả API danh sách.
- **Đặt lịch mới (`POST /api/bookings`)**:
  - Khi kiểm tra trùng lịch (`room_id = ? AND date = ? AND start_time < ? AND end_time > ?`), chỉ xét các lịch chưa hủy (`AND cancelled_at IS NULL`).
  - Khung giờ của một lịch đã hủy (`cancelled_at IS NOT NULL`) phải cho phép đặt lại bình thường.

## 3. Quy tắc giao diện (`src/MyBookings.jsx`)

- Khi người dùng xác nhận hủy lịch trên màn hình **Lịch của tôi**, frontend phải gọi `PATCH /api/bookings/${id}/cancel`.
- Giữ nguyên cơ chế xác nhận trực tiếp trên thẻ ("Hủy lịch" → "Chắc chắn hủy" / "Giữ lại") và trạng thái rỗng kèm nút "Đặt phòng" khi danh sách trống.
- Lịch đã hủy không hiển thị trong danh sách **Lịch của tôi** (cả ngay sau khi hủy và khi tải lại trang).

## 4. Tiêu chí kiểm chứng sau khi sửa

1. Hủy một lịch rồi chạy `npm run show:bookings`: dòng lịch đó vẫn còn trong bảng và có giá trị ở cột `cancelled_at`.
2. Trên màn hình **Lịch của tôi** và `GET /api/bookings`: lịch đã hủy không còn xuất hiện; request hủy gửi đi là `PATCH /api/bookings/:id/cancel` trả về `200`.
3. Vào màn hình **Đặt phòng**, đặt lại đúng phòng, ngày và khung giờ của lịch vừa hủy: đặt thành công (`201`).
