# Bằng chứng kiểm thử API & CSDL (`npm run show:bookings`)

## 1. Trước khi sửa (bản gốc `ex03/app`)

```text
TC2 empty       -> HTTP 400 {"error":"Lý do hủy cần ít nhất 5 ký tự"}
TC3 5 spaces    -> HTTP 200 {"ok":true}   <-- KHÔNG ĐẠT (lọt 5 dấu cách vào DB)
TC5 201 chars   -> HTTP 200 {"ok":true}   <-- KHÔNG ĐẠT (lọt 201 ký tự vào DB)
```

Kết quả `npm run show:bookings` trước khi sửa:
- `id=1` (`Họp nhóm tuần`): `cancel_reason = '     '` (5 dấu cách bị lưu vào DB)
- `id=2` (`Demo cho khách`): `cancel_reason = 'aaaa...a'` (201 ký tự bị lưu vào DB)

## 2. Sau khi sửa theo spec mới (`docs/specs/cancel-reason.md`)

```text
TC2 empty                -> HTTP 400 {"error":"Vui lòng nhập lý do hủy lịch (không chỉ gồm khoảng trắng)"}
TC3 5 spaces             -> HTTP 400 {"error":"Vui lòng nhập lý do hủy lịch (không chỉ gồm khoảng trắng)"}
TC4 3 real chars padded  -> HTTP 400 {"error":"Lý do hủy cần ít nhất 5 ký tự thật"}
TC5 201 chars            -> HTTP 400 {"error":"Lý do hủy tối đa 200 ký tự"}
After invalid cases, Nam active bookings count: 2

TC6 5 real chars padded ("  Huy 1  ") -> HTTP 200 {"ok":true}
TC7 exactly 200 chars                 -> HTTP 200 {"ok":true}
After valid cases, Nam active bookings count: 0
```

Kết quả `npm run show:bookings` sau khi sửa:
- `id=1` (`Họp nhóm tuần`): `cancelled_at` có giá trị, `cancel_reason = 'Huy 1'` (đã cắt khoảng trắng đầu/cuối)
- `id=2` (`Demo cho khách`): `cancelled_at` có giá trị, `cancel_reason` lưu đủ 200 ký tự `'a'`
- `id=3` (`Phỏng vấn`, owner `Hà`): `cancelled_at = null`, `cancel_reason = null` (không bị ảnh hưởng)
