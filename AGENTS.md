## Lệnh

- Chạy kiểm tra đầy đủ (test và kiểm tên): `npm run check`
- Chạy test: `npm test`
- Chạy API: `npm start`

## Cấu trúc thư mục

- `src/server.js`: khai báo bảng `routes` và `createServer`
- `src/routes/devices.js`: các hàm xử lý route thiết bị
- `src/store/device_store.js`: `readDevices`, `writeDevices` đọc và ghi dữ liệu
- `src/lib/text.js`: `normalizeCode`, `compareCode`, `sameName`
- `src/lib/reply.js`: `reply`, `replyError`, `readBody`
- `data/devices.json`: dữ liệu mượn thiết bị thật của nhóm
- `scripts/check_names.js`: kiểm tra quy ước đặt tên
- `test/start_server.js`: `startServer` mở API với dữ liệu tạm cho test

## Quy ước code

- Tên tệp mã nguồn và test dùng chữ thường nối bằng dấu gạch dưới `_`, ví dụ `device_store.js` hoặc `check_list.test.js`.
- Đường dẫn route dùng chữ thường nối bằng dấu gạch ngang `-`, ví dụ `/devices/:code/borrow`; khai báo trong bảng `routes` của `src/server.js`.
- Tên hàm xử lý route bắt đầu bằng `on` + việc, ví dụ `onListDevices`.
- Chuẩn hóa mã và xếp mã dùng sẵn `normalizeCode`, `compareCode` (và `sameName`) từ `src/lib/text.js`, không viết lại hàm mới.
- Trả kết quả qua `reply` và trả lỗi qua `replyError` từ `src/lib/reply.js`.

## Không được làm

- Không sửa tay hoặc để code thử nghiệm ghi vào `data/devices.json` (đây là sổ mượn thật của nhóm).
- Không sửa `scripts/check_names.js` để lách lỗi (sai tên thì sửa tên theo quy ước).
- Không cài thêm gói npm ngoài (dự án chỉ dùng Node thuần).
- Không tự chạy `git commit` thay Nam (Nam đọc diff rồi mới commit).
