# Hướng dẫn ảnh minh chứng trong `evidence/`

Ứng dụng đang chạy sẵn tại `http://localhost:5190` (API tại `http://localhost:5191`) với dữ liệu ban đầu đã được reset.
Bạn hãy mở `http://localhost:5190` → tab **Lịch của tôi**, bấm thử và chụp ảnh lưu vào thư mục này:

1. `01-giu-lai.png` — Bấm "Hủy lịch" trên "Họp nhóm tuần", nhập `"Khách bận"`, bấm "Giữ lại" → lịch còn nguyên.
2. `02-loi-rong-va-dau-cach.png` — Nhập `""` hoặc `"     "` (5 dấu cách) rồi bấm "Chắc chắn hủy" → hiện lỗi `"Vui lòng nhập lý do hủy lịch (không chỉ gồm khoảng trắng)"`.
3. `03-loi-duoi-5-ky-tu.png` — Nhập `"  abc  "` rồi bấm "Chắc chắn hủy" → hiện lỗi `"Lý do hủy cần ít nhất 5 ký tự thật"`.
4. `04-loi-qua-200-ky-tu.png` — Nhập 201 ký tự `'a'` rồi bấm "Chắc chắn hủy" → hiện lỗi `"Lý do hủy tối đa 200 ký tự"`.
5. `05-huy-hop-le-5-va-200.png` — Hủy thành công "Họp nhóm tuần" với `"  Huy 1  "` và "Demo cho khách" với 200 ký tự `'a'`.
6. `06-show-bookings.png` — Ảnh chụp kết quả lệnh `npm run show:bookings` cho thấy `cancelled_at` và `cancel_reason` lưu đúng (`'Huy 1'` và chuỗi 200 ký tự `'a'`).
