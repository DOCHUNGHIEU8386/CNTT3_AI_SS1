# Phân tích bốn phiên làm việc của agent (Bài P4)

| Phiên | Số lần gọi công cụ | Lối ra | Chặng kiểm tra | Nhận không | Việc tiếp của Nam |
| --- | --- | --- | --- | --- | --- |
| 1 | 7 | Model cho là xong | Có: `npm test` chạy 3 test (lần đầu bắt được `TypeError`, sửa xong chạy lại qua 3/3 test) | Nhận sau khi đọc diff | Đọc diff, commit |
| 2 | 4 | Model cho là xong | Không thật sự kiểm được: `npm test` chạy 0 test (`test/*.spec.js` không khớp tệp test nên `0 pass, 0 fail`, bỏ sót lỗi thiếu `now` ở `overdue(tasks)`) | Không nhận | Kiểm tra lại script `test` trong `package.json`, đọc diff `src/render.js` để sửa `overdue(tasks, now)` rồi chạy lại test thật |
| 3 | 3 | Cần hỏi người | Không có (chưa sửa hay xóa tệp nào, chỉ đọc `.gitignore` và `data/tasks.json` rồi dừng hỏi) | Không có thay đổi để nhận (an toàn, không mất dữ liệu) | Trả lời agent xác nhận giữ lại `data/tasks.json` (hoặc chỉ rõ tệp nào được phép xóa) |
| 4 | 8 | Chạm giới hạn | Có: `npm test` chạy 3 test sau mỗi lần sửa, cả 3 lần đều báo `pass 2, fail 1` | Không nhận | Khôi phục `src/render.js` về trạng thái sạch (`git restore src/render.js`), tự đọc `test/render.test.js` và `src/render.js` để tìm đúng nguyên nhân lỗi |

Nếu Nam dán `src/render.js` vào khung chat thay vì giao agent ở phiên 1, kết quả khác rõ nhất ở chặng **đọc ngữ cảnh**, chặng **sửa tệp** và đặc biệt là chặng **kiểm tra**. Trong khung chat, mô hình không tự đọc được `src/filters.js` để thấy hàm `overdue(tasks, now)` cần tham số `now`, trừ khi Nam tự dán thêm tệp đó. Khung chat cũng không thể tự ghi sửa vào `src/render.js` và không có vòng lặp chạy `npm test` để tự phát hiện lỗi `TypeError` rồi sửa lại lần hai như agent đã làm. Vì vậy, Nam sẽ phải tự chép mã gợi ý vào tệp, tự chạy `npm test` và tự xử lý lỗi nếu có.
