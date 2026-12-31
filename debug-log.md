# Bài 3: Nhật ký tái hiện, sửa và chống quay lại

- Họ tên: Đặng Tô Ngọc Dũng
- Lớp: CNTT3
- Phiên bản Node (`node --version`): v22.20.0

Mức AI: AI-0 (không hỏi agent ở cả bốn bước).

Mỗi bước một dòng. Cột "Lệnh" ghi lệnh đã chạy (trong dấu backtick); cột cuối chép kết quả đọc được (dòng tổng kết, số tiền, dòng lỗi).

| Bước | Việc đã làm | Lệnh | Kết quả đọc được |
|---|---|---|---|
| 1. Giả thuyết | Chạy lệnh chị Ba và thử thêm khoảng 08/12–09/12; đọc `src/routes/report.js` thấy dòng 14 so sánh `returned_at` (chuỗi ngày giờ) với `to` (chuỗi ngày), nên cận trên `returned_at <= ?` cắt tại 00:00 của ngày cuối và loại mọi đơn trả sau 00:00 ngày đó. | `node scripts/try-api.js GET "/reports/revenue?from=2026-12-14&to=2026-12-15"` và `node scripts/try-api.js GET "/reports/revenue?from=2026-12-08&to=2026-12-09"` | 14/12–15/12: `order_count` 2, `total_amount` 156000 (chỉ đơn 6, 7). 08/12–09/12: `order_count` 0, `total_amount` 0 dù đơn 3 trả lúc 09/12 09:30. Giả thuyết: điều kiện `returned_at <= ?` ở dòng 14 loại các đơn trả sau 00:00 của ngày cuối. |
| 2. Tái hiện | Chép khung thành `test/revenue-last-day.test.js`, điền `from=2026-12-14&to=2026-12-15`, danh sách đơn đếm tay `[6, 7, 8, 9]` và tổng đếm tay 382000; chạy kiểm test đỏ đúng lý do rồi commit. | `node ../check.mjs red test/revenue-last-day.test.js` và `git add test && git commit -m "Tái hiện: báo cáo doanh thu thiếu đơn trả trong ngày cuối"` | `tests 1, pass 0, fail 1`; Đỏ: tái hiện: báo cáo 14/12 đến 15/12 thiếu đơn trả trong ngày cuối; Dòng lỗi: `AssertionError`; Lý do: kết quả khác kết quả mong đợi: lỗi hiện ra. Đỏ đúng lý do. Commit `e3917eb`. |
| 3. Sửa đúng gốc | Sửa một dòng ở `src/routes/report.js:14`: đổi `returned_at <= ?` thành `returned_at < date(?, '+1 day')` để lấy trọn ngày cuối; không sửa test. | `npm test`, `git diff --stat` và `node scripts/try-api.js GET "/reports/revenue?from=2026-12-14&to=2026-12-15"` | `npm test`: tests 10, pass 10, fail 0. `git diff --stat`: `src/routes/report.js` đổi 2 dòng (1 insertion, 1 deletion), 1 file changed. API: `order_count` 4, `total_amount` 382000, `total_amount_text` 382.000đ. |
| 4. Chống quay lại | Cất bản sửa vào stash, chạy test tái hiện phải đỏ; lấy lại bản sửa, chạy lại phải xanh; commit bản sửa. | `git stash push -- src/routes/report.js`, `node --test test/revenue-last-day.test.js`, `git stash pop`, `node --test test/revenue-last-day.test.js` và `git add src && git commit -m "Sửa lỗi: tính trọn ngày cuối trong báo cáo doanh thu"` | Lúc cất bản sửa: tests 1, pass 0, fail 1 (`AssertionError`, thiếu đơn 8, 9). Sau khi lấy lại: tests 1, pass 1, fail 0. Commit `f5f993b`. |

- Lời đoán "giờ quốc tế" của anh thợ đúng hay sai, lệnh nào cho thấy: Sai; lệnh `node scripts/try-api.js GET "/reports/revenue?from=2026-12-14&to=2026-12-15"` cho thấy đơn 8 trả 15/12 19:10 và đơn 9 trả 15/12 20:30 bị bỏ ngay trong ngày 15/12 chứ không bị tính sang ngày 16/12, vì cận trên `returned_at <= '2026-12-15'` cắt tại 00:00 ngày cuối.
- Mã hai commit của em (`git log --oneline -2`): `f5f993b Sửa lỗi: tính trọn ngày cuối trong báo cáo doanh thu` và `e3917eb Tái hiện: báo cáo doanh thu thiếu đơn trả trong ngày cuối`.
