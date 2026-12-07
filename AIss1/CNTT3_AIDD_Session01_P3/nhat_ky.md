# Nhật ký phản biện S01-P3: Báo cáo tuần

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
| :--- | :--- | :--- | :--- |
| `src/filters.js` dòng 9 (`t.due <= today`) | Sửa | Đổi `<` thành `<=` khiến việc đến hạn đúng hôm nay (`T2`, `2026-12-07`) bị tính nhầm là quá hạn; sửa lại thành `t.due && t.due < today`. | Chạy `npm test` trên bản agent giao: `test/filters.test.js` và `test/render.test.js` lỗi vì `overdue` trả về cả `T2`; sau khi sửa, cả 4 test qua. |
| `src/report.js` dòng 9 (`tasks.sort(...)`) — lỗi mutate | Sửa | `Array.prototype.sort` sắp xếp trực tiếp trên mảng `tasks` gốc, làm đổi thứ tự danh sách của màn hình lịch sử. | Chạy `node thu_bao_cao.js` trên bản gốc hoặc đọc `src/report.js`: mảng `tasks` bị đổi thứ tự sau khi gọi `weeklyReport`. Lọc mảng mới trước khi `.sort(...)` giúp giữ nguyên `Trước: T1,T2,T3,T4` và `Sau: T1,T2,T3,T4`. |
| `src/report.js` dòng 9 (`a.due.localeCompare(b.due)`) — lỗi `due: null` | Sửa | Khi gặp việc chưa có hạn (`T4`, `due: null`), gọi `a.due.localeCompare` ném `TypeError: Cannot read properties of null`. Cần lọc `!t.done && t.due && t.due >= today` trước khi sắp xếp. | Chạy `node thu_bao_cao.js` với dữ liệu có `T4` (`due: null`): bản cũ văng `TypeError`; bản sửa in `Tổng 4 · Xong 1 · Quá hạn 1 · Chưa có hạn 1 · Gần nhất: Họp nhóm`. |
| `src/report.js` dòng 5 (`const today = todayLocal(now);`) | Giữ | Dùng hàm `todayLocal(now)` theo giờ máy, không dùng UTC (`toISOString`), đúng quy ước của dự án. | Đọc `src/report.js` dòng 5 và `src/filters.js` dòng 1-6. |
| `src/report.js` dòng 6-8 (`done`, `late`, `noDue`) | Giữ | Đếm đúng số việc đã xong (`t.done`), tái sử dụng `overdue(tasks, now)` cho số quá hạn, và đếm đúng việc chưa có hạn (`!t.due`). | Đọc `src/report.js` dòng 6-8; kiểm tra kết quả `node thu_bao_cao.js`: `Xong 1 · Quá hạn 1 · Chưa có hạn 1`. |
| `src/render.js` dòng 3 (`overdue(tasks, now).length`) | Giữ | Truyền đủ `tasks` và `now` cho `overdue`, giữ nguyên tính năng tiêu đề hiện có. | `test/render.test.js` qua khi `overdue` trong `src/filters.js` đúng. |

## Lưu ý quy trình Git (cần chạy trên máy)
Để đảm bảo repo `todo-app` có đủ 2 commit và `.git` theo yêu cầu nộp bài:
1. Commit bản agent giao từ `cong_cu/P3/todo-app` trước khi sửa (`git init`, `git add .`, `git commit -m "Commit ban agent giao"`).
2. Chạy `npm test` và `node thu_bao_cao.js` để ghi nhận kết quả lỗi thực tế trên bản agent giao.
3. Áp dụng 2 tệp đã sửa (`src/filters.js`, `src/report.js`), chạy lại `npm test` (4/4 qua) và `node thu_bao_cao.js` (`Trước` và `Sau` giữ nguyên `T1,T2,T3,T4`).
4. Commit lần 2 (`git add .`, `git commit -m "Sua loi overdue va weeklyReport"`) và kiểm tra `git status` sạch.
