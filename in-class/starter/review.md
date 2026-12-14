# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | tests 11, pass 11, fail 0 |
| `npm run check` | Sai tên tệp: src/routes/checkList.js (chữ thường, nối bằng dấu _)
Sai tên tệp: test/checkList.test.js (chữ thường, nối bằng dấu _)
Sai đường dẫn route: GET /devices/checkList (chữ thường, nối bằng dấu -)
Sai tên hàm xử lý: getCheckList cho GET /devices/checkList (bắt đầu bằng on)
Kiểm tên: 4 chỗ sai. |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` viết hoa giữa chừng thay vì chữ thường nối bằng dấu `_` | Tin 6 | Chạy `npm run check`, `git status --short` |
| Tên tệp test `test/checkList.test.js` viết hoa giữa chừng thay vì chữ thường nối bằng dấu `_` | Tin 6 | Chạy `npm run check`, `git status --short` |
| Đường dẫn route `GET /devices/checkList` viết hoa giữa chừng thay vì chữ thường nối bằng dấu `-` | Tin 7 | Chạy `npm run check`, `git diff`, đọc `src/server.js` |
| Tên hàm xử lý route `getCheckList` không bắt đầu bằng `on` (như `onListDevices`) | Tin 8 | Chạy `npm run check`, đọc `src/server.js` và `src/routes/checkList.js` |
| Tách hàm xử lý route sang tệp mới `src/routes/checkList.js` thay vì viết trong `src/routes/devices.js` | Tin 8 | Chạy `git status --short`, đọc `src/routes/checkList.js` và `src/routes/devices.js` |
| Hàm viết mới `cleanCode` trùng chức năng chuẩn hóa mã với hàm có sẵn `normalizeCode` (ở `src/lib/text.js`) | Tin 4 (cập nhật tên và đường dẫn ở tin 10 / commit `671b810`) | Đọc `src/routes/checkList.js`, `src/lib/text.js`, chạy `git show 671b810` |
| Hàm viết mới `codeOrder` trùng chức năng xếp mã với hàm có sẵn `compareCode` (ở `src/lib/text.js`) | Tin 4 (cập nhật đường dẫn ở tin 10 / commit `671b810`) | Đọc `src/routes/checkList.js`, `src/lib/text.js`, chạy `git show 671b810` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Tuy `npm test` qua 11/11 nhưng `npm run check` báo 4 chỗ sai quy ước đặt tên (tên tệp, đường dẫn route, tên hàm xử lý) và agent còn tách sai tệp route cũng như viết mới `cleanCode`, `codeOrder` trùng với `normalizeCode`, `compareCode` đã có trong `src/lib/text.js`. Cần trả lại để sửa đúng quy ước nhóm trước khi nhận và commit.
