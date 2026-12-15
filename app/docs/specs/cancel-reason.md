# Spec: Ghi lý do khi hủy lịch

## Vấn đề
Lễ tân không biết vì sao một lịch bị hủy.

## Phạm vi
- Làm: nhập lý do khi hủy lịch ở màn "Lịch của tôi"; lưu cùng lịch đã hủy.
- Không làm: sửa lý do sau khi hủy; màn xem lịch đã hủy; gửi thông báo.

## Hành vi
Bấm "Hủy lịch", nhập lý do, bấm "Chắc chắn hủy".

## Trường hợp biên
- Lý do để trống (`""`) hoặc chỉ gồm khoảng trắng/xuống dòng (ví dụ `"     "`): không hợp lệ, không được hủy lịch, báo rõ cần nhập lý do.
- Lý do có khoảng trắng đầu/cuối khiến tổng độ dài ≥ 5 nhưng số ký tự thật sau khi bỏ khoảng trắng đầu/cuối `< 5` (ví dụ `"  abc  "`): không hợp lệ, không được hủy lịch, báo rõ cần ít nhất 5 ký tự.
- Lý do có đúng `5` ký tự thật (kể cả có khoảng trắng đầu/cuối, ví dụ `"  Huy 1  "`): hợp lệ, hủy lịch thành công và lưu chuỗi đã bỏ khoảng trắng đầu/cuối (`"Huy 1"`).
- Lý do có đúng `200` ký tự thật: hợp lệ, hủy lịch thành công và lưu đủ 200 ký tự.
- Lý do dài hơn `200` ký tự thật (ví dụ `201` ký tự): không hợp lệ, không được hủy lịch, báo rõ lý do tối đa 200 ký tự.
- Người dùng mở khung hủy (có thể đã nhập dở lý do hoặc vừa gặp thông báo lỗi) rồi bấm "Giữ lại": đóng khung hủy, xóa lỗi cũ, lịch giữ nguyên và dữ liệu không đổi.

## Tiêu chí nghiệm thu

| STT | Cho trước | Khi | Thì | Kết quả thử |
|---|---|---|---|---|
| 1 | Lịch "Họp nhóm tuần" đang đặt ở màn "Lịch của tôi" | Bấm "Hủy lịch", nhập `"Khách bận"`, rồi bấm "Giữ lại" | Khung hủy đóng lại, lịch "Họp nhóm tuần" còn nguyên trên web; `npm run show:bookings` cho thấy `cancelled_at` và `cancel_reason` là `null` | Đạt (đã kiểm tra logic `keepBooking` xóa state/lỗi và DB không đổi) |
| 2 | Lịch "Họp nhóm tuần" đang đặt | Bấm "Hủy lịch", để trống ô lý do, bấm "Chắc chắn hủy" | Hiện báo lỗi rõ yêu cầu nhập lý do hủy; lịch còn nguyên trên web và trong DB (`cancelled_at = null`, `cancel_reason = null`) | Đạt — Trước sửa: HTTP 400 (thông báo chưa phân biệt); Sau sửa: HTTP 400 `"Vui lòng nhập lý do hủy lịch (không chỉ gồm khoảng trắng)"`, lịch còn nguyên |
| 3 | Lịch "Họp nhóm tuần" đang đặt | Bấm "Hủy lịch", nhập `"     "` (5 dấu cách), bấm "Chắc chắn hủy" | Hiện báo lỗi rõ yêu cầu nhập lý do hủy (không chấp nhận chỉ khoảng trắng); lịch còn nguyên trên web và trong DB | Đạt — Trước sửa: **KHÔNG ĐẠT** (HTTP 200, lưu `'     '` vào DB); Sau sửa: HTTP 400 `"Vui lòng nhập lý do hủy lịch (không chỉ gồm khoảng trắng)"`, lịch còn nguyên |
| 4 | Lịch "Họp nhóm tuần" đang đặt | Bấm "Hủy lịch", nhập `"  abc  "` (3 ký tự thật, tổng 7 ký tự), bấm "Chắc chắn hủy" | Hiện báo lỗi rõ lý do cần ít nhất 5 ký tự; lịch còn nguyên trên web và trong DB | Đạt — Trước sửa: **KHÔNG ĐẠT** (vượt qua `reason.length < 5`); Sau sửa: HTTP 400 `"Lý do hủy cần ít nhất 5 ký tự thật"`, lịch còn nguyên |
| 5 | Lịch "Họp nhóm tuần" đang đặt | Bấm "Hủy lịch", nhập chuỗi 201 ký tự `'a'`, bấm "Chắc chắn hủy" | Hiện báo lỗi rõ lý do tối đa 200 ký tự; lịch còn nguyên trên web và trong DB | Đạt — Trước sửa: **KHÔNG ĐẠT** (HTTP 200, lưu 201 ký tự vào DB); Sau sửa: HTTP 400 `"Lý do hủy tối đa 200 ký tự"`, lịch còn nguyên |
| 6 | Lịch "Họp nhóm tuần" đang đặt | Bấm "Hủy lịch", nhập `"  Huy 1  "` (đúng 5 ký tự thật `"Huy 1"`), bấm "Chắc chắn hủy" | Lịch biến mất khỏi màn "Lịch của tôi"; `npm run show:bookings` cho thấy `cancelled_at` có giá trị và `cancel_reason` lưu `"Huy 1"` | Đạt — HTTP 200, `cancelled_at` được ghi, `cancel_reason = 'Huy 1'` (đã cắt khoảng trắng đầu/cuối) |
| 7 | Lịch "Demo cho khách" đang đặt | Bấm "Hủy lịch", nhập chuỗi đúng 200 ký tự `'a'`, bấm "Chắc chắn hủy" | Lịch biến mất khỏi màn "Lịch của tôi"; `npm run show:bookings` cho thấy `cancelled_at` có giá trị và `cancel_reason` lưu đủ 200 ký tự `'a'` | Đạt — HTTP 200, `cancelled_at` được ghi, `cancel_reason` lưu đủ 200 ký tự `'a'` |
