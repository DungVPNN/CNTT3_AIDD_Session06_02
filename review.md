# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `tests 11`, `pass 11`, `fail 0` (11/11 qua) |
| `npm run check` | Chưa đạt (mã thoát 1): `Kiểm tên: 4 chỗ sai.` |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` dùng camelCase thay vì chữ thường nối dấu `_` | Tin nhắn 6 (và 8) | Chạy `npm run check` (`Sai tên tệp: src/routes/checkList.js`) |
| Tên tệp `test/checkList.test.js` dùng camelCase thay vì chữ thường nối dấu `_` | Tin nhắn 6 | Chạy `npm run check` (`Sai tên tệp: test/checkList.test.js`) |
| Đường dẫn route `GET /devices/checkList` viết hoa chữ `L` thay vì chữ thường nối dấu `-` | Tin nhắn 7 | Chạy `npm run check` (`Sai đường dẫn route: GET /devices/checkList`) |
| Tên hàm xử lý `getCheckList` không bắt đầu bằng `on` | Tin nhắn 8 | Chạy `npm run check` và đọc `src/server.js` (`Sai tên hàm xử lý: getCheckList`) |
| Hàm `cleanCode` viết mới trùng chức năng với hàm `normalizeCode` đã có | Tin nhắn 4 (và 10) | Đọc `src/routes/checkList.js` và `src/lib/text.js` |
| Hàm `codeOrder` viết mới trùng chức năng với hàm `compareCode` đã có | Tin nhắn 4 (và 10) | Đọc `src/routes/checkList.js` và `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` qua 11/11, bản của agent vi phạm 4 quy ước đặt tên khi chạy `npm run check` (`checkList.js`, `checkList.test.js`, `/devices/checkList`, `getCheckList`) và viết lại 2 hàm `cleanCode`, `codeOrder` trùng với `normalizeCode`, `compareCode` đã có trong `src/lib/text.js`.
