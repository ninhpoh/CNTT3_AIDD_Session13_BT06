# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `# TASK: Refactor phần đọc dữ liệu dùng chung – ex06` (tách phần đọc dữ liệu gửi lên trong `server/index.js` thành hàm dùng chung cho 3 đường đặt phòng, hủy phòng, đổi giờ; giữ nguyên xử lý dữ liệu trống; chạy `npm test`, `capture-responses.js`, so sánh `before.txt`/`after.txt` và commit) | Đã chạy baseline (`npm test`: 27/27 pass; `before.txt`: 15 responses), tạo hàm `readJsonBody(request, {allowEmpty = false})` trong `app/server/index.js`, thay thế 3 route, chạy lại `npm test` (27/27 pass) và `git diff --no-index before.txt after.txt` (giống nhau 100%). Báo chưa commit được vì chưa có Git repo. | Kiểm tra `app/server/index.js`, xác nhận `npm test` (27/27 pass) và `git diff --no-index before.txt after.txt` không có khác biệt (`DIFF_EXIT=0`). |
| 2 | `commit lại` | Đã stage duy nhất `app/server/index.js` và tạo commit `a15e8c3` với message `refactor: extract shared request body reader`, không commit file test hay `before.txt`/`after.txt`. | Kiểm tra `git log -1 --oneline` (`a15e8c3 refactor: extract shared request body reader`) và `git status --short` xác nhận chỉ `app/server/index.js` được commit. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Ở lần 1, agent hoàn thành refactor và kiểm chứng nhưng chưa thực hiện được bước Phase 4 (Commit) do thư mục `ex06` chưa có Git repository (`fatal: not a git repository`).
- Phát hiện bằng cách nào: Đọc báo cáo kết quả lần 1 của agent và kiểm tra trạng thái thư mục `ex06`.
- Đã xử lý và kiểm lại ra sao: Khởi tạo Git repository tại `ex06` và yêu cầu agent `commit lại`; sau đó kiểm tra `git log -1 --oneline` (`a15e8c3`) và `git status --short` để xác nhận chỉ commit `app/server/index.js`, không sửa file test và không commit `before.txt`, `after.txt`.
