## P4. Bốn phiên, ba lối ra

- Mức AI: AI-0 (tự đọc, tự phân tích; không nhờ AI)
- Mức: Phân tích (nâng cao, tùy chọn)
- Kiến thức: agent = model + vòng lặp, bốn chặng, ba lối ra, khác khung chat (Lesson 02)

**Bối cảnh.** Cuối tuần, chị Linh hỏi Nam: "Bốn phiên agent hôm qua, phiên nào nhận được kết quả, phiên nào cần người làm tiếp?" Nam chỉ còn bản ghi các lần gọi công cụ. Agent báo "đã xong" chưa chắc đã xong; agent dừng lại hỏi chưa chắc là hỏng.

**Yêu cầu.** Đọc `phien_lam_viec.md`. Với từng phiên, ghi: số lần gọi công cụ; phiên ra khỏi vòng lặp bằng lối nào (model cho là xong, cần hỏi người, chạm giới hạn); chặng kiểm tra có thật sự kiểm được gì không; có nhận kết quả không; việc tiếp theo của Nam. Sau bảng, viết 3-5 câu: nếu Nam dán `src/render.js` vào khung chat thay vì giao agent ở phiên 1, kết quả khác ở chặng nào.

**Đầu vào.** `phien_lam_viec.md`.

**Đầu ra.** `tra_loi.md`. Dòng mẫu:

| Phiên | Số lần gọi công cụ | Lối ra | Chặng kiểm tra | Nhận không | Việc tiếp của Nam |
|---|---|---|---|---|---|
| 1 | 7 | Model cho là xong | Có: `npm test` chạy 3 test | Nhận sau khi đọc diff | Đọc diff, commit |
| 2 | ... | ... | ... | ... | ... |
