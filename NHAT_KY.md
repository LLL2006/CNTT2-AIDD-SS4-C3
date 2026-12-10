# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: Bùi Đức Lọi
- Lớp: HN-KS24-CNTT2
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (hỏi trước khi chạy lệnh terminal và thay đổi tệp)
- Ngày làm: 10/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js list > ../ban_luu.txt` | `#1 [x] Đặt phòng họp`, `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` |
| Sau khi agent xong: chạy thật | `node todo.js undone 1` | `Đã mở lại #1: Đặt phòng họp` |
| Sau khi agent xong: kiểm tra lỗi | `node todo.js undone abc` | `Số việc không hợp lệ: "abc".` (mã thoát 1) |
| Sau khi agent xong: bản sau | `node todo.js done 1` rồi `node todo.js list > ../ban_sau.txt` | `Đã xong #1: Đặt phòng họp`; `#1 [x] Đặt phòng họp`, `#2 [ ] Gửi lịch demo` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì (mã thoát 0, hai bản giống hệt nhau) |
| Xem agent đã sửa gì | `git diff --stat` | `todo.js \| 19 ++++++++++++++++---` (1 file changed, 16 insertions(+), 3 deletions(-)) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` ngay khi agent hoàn thành | `8/8 tình huống đạt.` — cả lệnh cũ, mở lại việc, chỉ đụng việc chỉ định và 4 trường hợp lỗi đều `ĐẠT` |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | Chỉ có duy nhất tệp `todo.js` bị sửa (`16 insertions(+), 3 deletions(-)`), không tạo hay sửa tệp nào khác |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, `node todo.js undone abc`, rồi `node todo.js done 1` và so `ban_luu.txt` với `ban_sau.txt` | `undone 1` in `Đã mở lại #1: Đặt phòng họp`, `list` hiện `#1 [ ] Đặt phòng họp`; `undone abc` in 1 dòng lỗi và thoát mã 1; so sánh `ban_luu.txt` và `ban_sau.txt` giống hệt nhau |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Thêm hàm `findTask` dùng chung cho `done` và `undone` trong `todo.js` | Giữ | Tránh lặp lại phần kiểm tra số hợp lệ và tìm việc, vẫn giữ nguyên hành vi lệnh `done` |
| Hàm `undone` kiểm tra `!task.done`, cập nhật `done = false`, lưu `todos.json` và in `Đã mở lại #<id>: <title>` | Giữ | Đạt 8/8 bài kiểm tra trong `kiem_tra.js` và đúng hợp đồng trong `YEU_CAU.md` |
| Không có tệp nào ngoài `todo.js` bị sửa hoặc tạo thêm | Giữ | Đúng ràng buộc chỉ sửa `todo.js` |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không (chỉ sửa `todo.js`)

## 5. Lịch sử commit (`git log --oneline`)

```text
15ed883 Thêm lệnh undone
add3699 Yêu cầu: lệnh undone
f0771eb Điểm xuất phát
```
