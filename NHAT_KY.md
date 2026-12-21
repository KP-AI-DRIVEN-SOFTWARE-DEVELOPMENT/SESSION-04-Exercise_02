# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

- Họ tên: Phan Trung Kiên
- Lớp: CNTT
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (Accept/Reject)
- Ngày làm: 2026-12-21

## 1. Các lệnh đã chạy, kết quả đọc được

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: kiểm thử ban đầu | `node kiem_tra.js` | `5/8 tình huống đạt` (chưa có `undone`) |
| Trước khi giao: bản lưu | `node todo.js list > ../ban_luu.txt` | Lưu 2 việc (`#1 [x] Đặt phòng họp`, `#2 [ ] Gửi lịch demo`) |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt` |
| Sau khi agent xong: chạy thật | `node todo.js undone 1` | `Đã mở lại #1: Đặt phòng họp`, sau đó `list` hiện `#1 [ ]` |
| Sau khi agent xong: trường hợp lỗi | `node todo.js undone 2` | `Việc #2 chưa xong.` (mã thoát 1, dữ liệu giữ nguyên) |
| Sau khi agent xong: bản sau | `node todo.js done 1 && node todo.js list > ../ban_sau.txt` | Đưa `#1` về `[x]` và lưu bản sau |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì (hai bản giống hệt nhau) |
| Xem agent đã sửa gì | `git diff --stat` | Chỉ sửa `todo.js` |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` | `8/8 tình huống đạt` |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | Chỉ `todo.js` bị sửa; không thêm tệp lạ, không sửa `HOP_DONG.md` hay `kiem_tra.js` |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, `node todo.js undone 2`, so `ban_luu.txt` với `ban_sau.txt` | Mở lại `#1` đúng mẫu, báo lỗi đúng khi `#2` chưa xong, dữ liệu cũ không đổi |

## 3. Quyết định

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `undone(args)` trong `todo.js` kiểm tra số hợp lệ, kiểm tra tồn tại, kiểm tra `!task.done`, đổi `task.done = false` và in `Đã mở lại #<số>: <tên việc>` | Giữ | Đạt `8/8` trong `node kiem_tra.js`, đúng hợp đồng `HOP_DONG.md` và không đổi các lệnh cũ |
| Không thấy chỗ hỏng nào và không có tệp thừa | Giữ | `git diff --stat` chỉ đổi `todo.js`, `git diff --no-index ../ban_luu.txt ../ban_sau.txt` không có khác biệt |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không

## 5. Lịch sử commit (`git log --oneline`)

```text
d2b4db1 Yêu cầu: lệnh undone
bdfa22f Điểm xuất phát
```
*(Sau commit này sẽ có thêm commit `Thêm lệnh undone`.)*
