# Bài 2: Ra giả thuyết cho báo lỗi doanh thu

- Họ tên: Nguyễn Mạnh Thắng
- Lớp: CNTT1

Mức AI: AI-0 (tự chạy lệnh, tự đọc mã, không hỏi AI).

**Trong thư mục này:** `owner-report.txt` (tin nhắn của chị Ba), `laundry-api/` (mã của tiệm, chạy được ngay, không cần git), `check-sheet.js` (công cụ kiểm phiếu: chạy lại từng lệnh của em và so số).

Lệnh chạy khi đứng trong `laundry-api` (Git Bash hoặc PowerShell đều được):

```
cd laundry-api
node scripts/try-api.js GET "/reports/revenue?from=2026-12-14&to=2026-12-15"
```

Dòng `ExperimentalWarning: SQLite ...` là cảnh báo của Node 22, bỏ qua. Mỗi lần chạy nạp lại dữ liệu mẫu, chạy bao nhiêu lần cũng không hỏng gì. Giờ trả của từng đơn xem ở trường `returned_at` trong `laundry-api/data/sample-data.json`.

## Phần A. Cho lỗi hiện ra rồi thử thêm

Lần 1 là lệnh chị Ba bấm (đã ghi sẵn lệnh). Lần 2 và 3 em tự chọn khoảng ngày khác để thử lời đoán. Cột cuối ghi các số `id` trong mảng `orders`, cách nhau dấu phẩy (không có đơn nào thì ghi `không có`).

| Lần | Lệnh | order_count | total_amount | Các đơn trong báo cáo (id) |
|---|---|---|---|---|
| 1 | `node scripts/try-api.js GET "/reports/revenue?from=2026-12-14&to=2026-12-15"` | 2 | 156000 | 6, 7 |
| 2 | `node scripts/try-api.js GET "/reports/revenue?from=2026-12-17&to=2026-12-17"` | 0 | 0 | không có |
| 3 | `node scripts/try-api.js GET "/reports/revenue?from=2026-12-14&to=2026-12-16"` | 4 | 382000 | 6, 7, 8, 9 |

## Phần B. Thử lời đoán "giờ quốc tế"

Anh thợ đoán: do giờ quốc tế, đơn trả **buổi tối** bị tính sang ngày hôm sau. Nếu đúng vậy thì đơn trả buổi sáng không bị mất.

- Lời đoán của anh thợ (Đúng / Sai): Sai
- Lần chạy chứng minh (số lần ở bảng trên): 2
- Vì sao (một câu, có nhắc giờ trả của một đơn): Đơn `id: 10` được trả vào buổi sáng lúc `08:00` ngày `2026-12-17` (`2026-12-17 08:00:00`, `36.000đ`) vẫn bị mất khi chạy `from=2026-12-17&to=2026-12-17`, chứng tỏ lỗi loại bỏ mọi đơn trong ngày cuối `to` chứ không chỉ đơn buổi tối.

## Phần C. Giả thuyết của em

Đọc `laundry-api/src/routes/report.js` (20 dòng).

- Dòng mã gây lỗi (dạng `src/routes/report.js:N`): `src/routes/report.js:14`
- Giả thuyết (một câu: mã đang so cái gì với cái gì, nên đơn nào bị loại): Mã đang so sánh chuỗi đầy đủ `returned_at` (dạng `YYYY-MM-DD HH:MM:SS`) với chuỗi ngày `to` (dạng `YYYY-MM-DD`) bằng `returned_at <= ?`, nên mọi đơn có giờ trả trong ngày `to` (kể cả buổi sáng như `08:00:00`) đều lớn hơn chuỗi `YYYY-MM-DD` theo thứ tự chữ cái và bị loại.
- Các đơn bị mất ở lần 1 (id): 8, 9

## Tự kiểm trước khi nộp

- [x] Đứng trong thư mục `ex2`, chạy `node check-sheet.js hypothesis-sheet.md`: mọi dòng phải là `ĐẠT`. Công cụ chạy lại từng lệnh ở Phần A và so với số em ghi.
- [x] Có ít nhất một lần chạy mà ngày cuối của khoảng là ngày có đơn trả buổi sáng.
- [x] Giả thuyết nói được vì sao đơn buổi sáng cũng mất, không chỉ đơn buổi tối.
