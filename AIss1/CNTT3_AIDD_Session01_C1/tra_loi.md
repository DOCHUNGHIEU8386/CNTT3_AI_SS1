# Trả lời S01-C1: Việc đến hạn hôm nay

## Phân tích từng dòng sai trong diff của agent

1. `const today = now.toISOString().slice(0, 10);`
   - **Lỗi:** Dùng `toISOString()` để lấy ngày theo giờ UTC thay vì giờ máy (`todayLocal(now)`).
   - **Hậu quả:** Ở Việt Nam (UTC+7), từ 00:00 đến 06:59 sáng giờ máy vẫn tương ứng với ngày hôm trước ở múi giờ UTC (ví dụ 06:30 ngày 08/12 giờ máy là 23:30 ngày 07/12 UTC), khiến `today` bị lệch về ngày hôm qua và trả về sai danh sách việc. Tương tự, ở các múi giờ âm (như New York), buổi tối giờ máy sẽ bị nhảy sang ngày hôm sau theo UTC.

2. `return tasks.filter(t => t.due === today);`
   - **Lỗi:** Chỉ kiểm tra hạn bằng `today` mà thiếu điều kiện việc chưa xong (`!t.done`).
   - **Hậu quả:** Các việc có hạn hôm nay nhưng đã hoàn thành (`done: true`, ví dụ `T5: Đặt phòng họp` ngày 07/12 hoặc `T3` ngày 06/12) vẫn bị liệt kê vào mục "Hôm nay cần xong", trái với định nghĩa đề bài.
