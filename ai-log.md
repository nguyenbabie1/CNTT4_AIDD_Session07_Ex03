# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | *(Dán toàn văn đề bài S07 Bài 03 - Tiêu chí nghiệm thu không bấm thử được)* | Phân tích hiện trạng `ex03/app`, chỉ ra 4 lỗi đối chiếu với `docs/team-messages.md` (không `.trim()` nên lọt 5 dấu cách, thiếu chặn >200 ký tự, thông báo lỗi chưa phân biệt rõ, nút Giữ lại chưa xóa lỗi cũ) và đề xuất bảng 7 tiêu chí nghiệm thu dạng Cho trước / Khi / Thì. | Đối chiếu trực tiếp từng mục với `docs/team-messages.md`, `docs/specs/cancel-reason.md`, `server/index.js` và `src/MyBookings.jsx`. |
| 2 | `bắt đầu` | Cập nhật `docs/specs/cancel-reason.md`, cài `npm install`, chạy thử bản gốc qua API + `npm run show:bookings` (chứng minh TC3 và TC5 bị lọt vào DB), sửa `server/index.js`, `src/MyBookings.jsx`, `src/styles.css`, chạy `vite build`, kiểm thử lại toàn bộ 7 tiêu chí sau khi sửa và gọi review độc lập. | Kiểm tra kết quả HTTP 400/200 cho cả 7 tiêu chí, kiểm tra bảng `npm run show:bookings` trước/sau khi sửa, xác nhận `cancel_reason` lưu chuỗi đã `.trim()` và đúng biên 5–200 ký tự; mở `http://localhost:5190` bấm thử và chụp ảnh vào `evidence/`. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Cách đếm "ký tự thật" (5–200 ký tự) | Dùng `reason.trim().length` để kiểm tra biên và lưu `reason.trim()` vào DB | Khớp đúng yêu cầu chị Linh (*"Gõ cho có kiểu mấy dấu cách là không tính"*, *"Ít nhất 5 ký tự thật, dài nhất 200 ký tự"*), tránh lưu khoảng trắng thừa đầu/cuối. |
| Có đặt `maxLength={200}` trên `<textarea>` hay không | Không khóa cứng `maxLength` trên ô nhập; cho nhập vượt 200 ký tự nhưng hiển thị bộ đếm `X/200 ký tự` và chặn kèm báo lỗi rõ khi bấm "Chắc chắn hủy" | Để người dùng (và người nghiệm thu TC5) thấy rõ thông báo lỗi *"Lý do hủy tối đa 200 ký tự"* khi nhập quá 200 ký tự, đúng quy tắc *"Nhập sai thì lịch giữ nguyên, báo rõ sai gì"*. |
| Vị trí hiển thị thông báo lỗi hủy lịch | Tách state `cancelError` hiển thị ngay trong khung xác nhận hủy (`.booking-edit-error`) và xóa khi bấm "Giữ lại" | Nhất quán với khung "Đổi giờ" (`editError`), giúp người dùng thấy lỗi ngay tại thẻ lịch đang thao tác và không còn lỗi dư khi hủy thao tác. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Công cụ trình duyệt tự động không kết nối được Chrome do máy chưa bật `chrome://inspect/#remote-debugging`, nên bước kiểm thử tự động chỉ xác minh được qua HTTP API, `npm run show:bookings` và `vite build`, chưa tự chụp ảnh giao diện trình duyệt vào `evidence/`.
- Phát hiện bằng cách nào: Thông báo lỗi từ browser subagent (`Could not find DevToolsActivePort`) và báo cáo trạng thái trung thực của agent.
- Đã xử lý và kiểm lại ra sao: Reset `server/data.db` về dữ liệu ban đầu, giữ sẵn server (`http://localhost:5191`) và web (`http://localhost:5190`) chạy ổn định, sau đó tự mở trình duyệt bấm thử lại 7 tiêu chí và lưu ảnh chụp màn hình vào `evidence/`.
