# Trả lời S01-N2: "Không có test nào lỗi"

## Kết quả `npm test` qua từng bước

1. **Trước khi sửa** (`package.json` dùng `"test": "node --test test/*.spec.js"`):
   - Kết quả: `# tests 0`, `# pass 0`, `# fail 0`.
   - Nguyên nhân: Cả 3 tệp test trong thư mục `test/` đều có đuôi `*.test.js` (`filters.test.js`, `render.test.js`, `tasks.test.js`), không khớp mẫu `test/*.spec.js` nên không có test nào được chạy.

2. **Sau lần sửa 1 — sửa `package.json` thành `"test": "node --test"`** *(cần tự chạy `npm test` trong `todo-app` để ghi nhận log thực tế trên máy)*:
   - Kỳ vọng khi chạy: `# tests 4`, `# pass 3`, `# fail 1`.
   - Nguyên nhân lỗi lộ ra: Test trong `test/render.test.js` lỗi (`TypeError: Cannot read properties of undefined (reading 'getFullYear')`) vì `src/render.js` gọi `overdue(tasks)` mà thiếu tham số `now`.

3. **Sau lần sửa 2 — sửa `src/render.js` thành `overdue(tasks, now)`** *(cần tự chạy `npm test` để xác nhận)*:
   - Kỳ vọng khi chạy: `# tests 4`, `# pass 4`, `# fail 0`.

## Vì sao câu "không có test nào lỗi" của agent đúng mà vẫn không đủ để nhận?

Câu nói của agent đúng về mặt câu chữ vì khi `npm test` chạy 0 test (`# tests 0`), số test bị lỗi đúng là `0` (`# fail 0`) và lệnh kết thúc không báo mã lỗi. Tuy nhiên, nó không đủ để nhận bài vì **chặng kiểm tra thực chất chưa kiểm tra được gì** (0 test được thực thi). Khi đọc kết quả kiểm tra, cần kiểm tra số test đã chạy (`# tests`) trước khi nhìn số test lỗi (`# fail`); nếu bỏ qua bước này, lỗi thiếu tham số `now` trong `src/render.js` sẽ bị lọt qua.
