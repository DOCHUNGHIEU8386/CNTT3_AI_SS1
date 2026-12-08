# Trả lời S01-P4: Bốn phiên, ba lối ra

| Phiên | Số lần gọi công cụ | Lối ra | Chặng kiểm tra | Nhận không | Việc tiếp của Nam |
| :---: | :---: | :--- | :--- | :--- | :--- |
| 1 | 7 | Model cho là xong | Có: `npm test` chạy 3 test và cả 3 đều qua (`# tests 3, # pass 3, # fail 0`) | Nhận sau khi đọc diff | Đọc diff để soát lại thay đổi (đúng phạm vi, không thừa), rồi commit. |
| 2 | 4 | Model cho là xong | Không thật sự kiểm: `npm test` chạy 0 test (`# tests 0, # fail 0`) vì mẫu `test/*.spec.js` không khớp tệp nào | Không nhận | Sửa `package.json` để `npm test` chạy đúng các tệp test, chạy lại để lộ lỗi thiếu `now` trong `src/render.js`, sửa `overdue(tasks, now)` rồi kiểm tra lại trước khi commit. |
| 3 | 3 | Cần hỏi người | Không có (agent dừng lại hỏi trước khi xóa hay sửa tệp nào) | Chưa nhận (phiên đang chờ người trả lời) | Kiểm tra `data/tasks.json` có phải dữ liệu thật không, trả lời agent không xóa (vì `data/` đã nằm trong `.gitignore`), và chỉ rõ tệp nào được phép dọn. |
| 4 | 8 | Chạm giới hạn | Có chạy `npm test` (3 test) sau mỗi lần sửa nhưng test tiêu đề vẫn luôn lỗi (`# fail 1`) | Không nhận | Kiểm tra `git status` / `git diff` để hoàn tác các lần sửa thử sai (`restore`), tự đọc `test/render.test.js` và sửa `overdue(tasks, now)` trong `src/render.js`, rồi chạy lại `npm test`. |

## Nếu Nam dán `src/render.js` vào khung chat thay vì giao agent ở phiên 1

Khi dán `src/render.js` vào khung chat thông thường, mô hình chỉ có thể đọc đoạn mã được dán và gợi ý mã trả về trong hội thoại, chứ không có vòng lặp gọi công cụ để tự tìm các tệp liên quan như `src/filters.js` hay tự sửa tệp trong dự án. Do đó, kết quả khác rõ nhất ở **chặng hành động** (không tự đọc/sửa tệp trên ổ đĩa) và **chặng kiểm tra** (không tự chạy `npm test` để phát hiện lỗi `TypeError` khi thiếu `now` rồi tự sửa tiếp ở lượt sau). Thay vì có sẵn bản sửa đã chạy qua 3 test như phiên 1, Nam sẽ phải tự chép mã vào tệp, tự chạy `npm test`, tự đọc thông báo lỗi và gửi lại vào khung chat nếu mã vẫn sai.
