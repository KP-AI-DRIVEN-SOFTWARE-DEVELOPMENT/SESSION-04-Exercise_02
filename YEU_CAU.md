# Yêu cầu cho lệnh `undone`

```text
Mục tiêu: Thêm lệnh `undone <số>` để mở lại một việc đã xong trong `todo.js`.
Bối cảnh: Dự án chỉ có tệp chạy chính `todo.js` (Node 22, không dùng gói npm ngoài), hiện có ba lệnh `add`, `list`, `done` và lưu dữ liệu trong `todos.json` cùng thư mục với `todo.js`. Hợp đồng chi tiết nằm trong `HOP_DONG.md`.
Ràng buộc: Chỉ sửa tệp `todo.js`. Không sửa `HOP_DONG.md`, `kiem_tra.js`, không cài gói npm, không đổi định dạng lưu trữ `todos.json`, giữ nguyên số của việc và các việc khác.
Tiêu chí hoàn thành:
- `node todo.js undone 1` (khi #1 đã xong): in `Đã mở lại #1: <tên việc>`, mã thoát 0, `node todo.js list` hiện `#1 [ ] <tên việc>`.
- `node todo.js undone 99`: in một dòng lỗi nêu không có việc #99, mã thoát 1, dữ liệu `todos.json` giữ nguyên.
- `node todo.js undone abc`: in một dòng lỗi nêu số việc không hợp lệ, mã thoát 1, dữ liệu `todos.json` giữ nguyên.
- `node todo.js undone`: in một dòng lỗi nêu số việc không hợp lệ, mã thoát 1, dữ liệu `todos.json` giữ nguyên.
- `node todo.js undone 2` (khi #2 chưa xong): in một dòng lỗi nêu việc #2 chưa xong, mã thoát 1, dữ liệu `todos.json` giữ nguyên.
- `node todo.js list`: hiển thị đúng các việc đã thêm và trạng thái xong/chưa xong như trước (cùng `node kiem_tra.js` đạt 8/8).
```
