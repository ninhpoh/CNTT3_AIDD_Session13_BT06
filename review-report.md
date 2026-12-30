# Biên bản review

Phạm vi review: `app/server/index.js` (tách hàm đọc JSON request body dùng chung `readJsonBody` cho 3 route: `POST /api/bookings`, `PATCH`/`POST /api/bookings/:id/cancel`, `PATCH /api/bookings/:id/reschedule`)
Ngày review: 2026-12-30

| # | Phát hiện | Mức agent xếp | Đã kiểm bằng cách nào | Phân loại | Quyết định và lý do |
|---|---|---|---|---|---|
| 1 | 3 route xử lý body rỗng khác nhau (`POST /api/bookings` trả 400, `/cancel` và `/reschedule` coi như `{}`), cần tham số `allowEmpty` trong `readJsonBody` để không làm đổi hành vi. | Trung bình | Chạy `npm test` (27/27 pass) và đối chiếu `before.txt` với `after.txt` qua `git diff --no-index before.txt after.txt` (15 responses khớp hoàn toàn). | đã xác nhận | Giữ nguyên tham số `allowEmpty` theo đúng hành vi hiện tại, tuân thủ ràng buộc không đổi API/response. |
| 2 | `readJsonBody` gộp cả bước đọc stream `for await` vào trong `try/catch` của caller và chuẩn hóa giá trị JSON falsy (`null`, `0`, `false`) thành `{}` qua `JSON.parse(raw) \|\| {}`. | Thấp | Đối chiếu các case body `null` trong `before.txt` và `after.txt`, kết hợp chạy `npm test` (27/27 pass). | đúng nhưng đã biết | Chấp nhận vì bảo toàn hành vi với payload JSON hợp lệ/falsy/lỗi, đồng thời gom logic đọc stream về một nơi. |
| 3 | Lần chạy đầu chưa commit được do thiếu Git repository; sau khi khởi tạo Git đã commit riêng `app/server/index.js` (`a15e8c3`) và loại trừ `before.txt`, `after.txt`. | Thấp | Kiểm tra `git log -1 --oneline` và `git status --short`. | đã xác nhận | Giữ nguyên commit `a15e8c3` chỉ chứa `app/server/index.js`, không sửa file test và không commit file snapshot. |

Phân loại: đã xác nhận / đúng nhưng đã biết / tùy bối cảnh / chưa kiểm / sai.
