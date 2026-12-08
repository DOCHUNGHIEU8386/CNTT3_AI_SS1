# Trả lời bài N3: Giữ phần đúng phạm vi, bỏ phần thừa

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
| --- | --- | --- | --- |
| `src/tasks.js` | Giữ | Đúng phạm vi yêu cầu: đổi tên trường `due` thành `dueDate` trong danh sách `tasks`. | `git diff src/tasks.js`, `git add src/tasks.js` |
| `src/filters.js` | Giữ | Đúng phạm vi yêu cầu: đổi `t.due` thành `t.dueDate` trong `overdue` để khớp với `src/tasks.js`. | `git diff src/filters.js`, `git add src/filters.js` |
| `src/app.js` | Bỏ (khôi phục) | Ngoài phạm vi: agent tự ý thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');`. | `git diff src/app.js`, `git restore src/app.js` |
| `package.json` | Bỏ (khôi phục) | Ngoài phạm vi: agent tự ý thêm `"version": "1.0.1"`. | `git diff package.json`, `git restore package.json` |
| `src/tasks.backup.js` | Bỏ (xóa) | Tệp thừa do agent tạo thêm, chưa theo dõi trong git (`??`). | `git status --short`, xóa tệp `src/tasks.backup.js` |
| `data/tasks.json` | Giữ nguyên (ngoài git) | Dữ liệu thật của nhóm, nằm trong `data/` đã được `.gitignore` bỏ qua; không đưa vào commit và không xóa. | `git status --short --ignored` (thấy `!! data/`) |
