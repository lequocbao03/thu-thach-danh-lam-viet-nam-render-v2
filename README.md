# Thử thách danh lam thắng cảnh Việt Nam

Bản chạy Node.js độc lập dành cho GitHub + Render, 2–50 người/phòng hoặc chơi thử một mình.

## Chạy trên Render
1. Giải nén ZIP. Tạo repository GitHub mới (khuyến nghị Private để hạn chế xem mã nguồn và đáp án).
2. Upload toàn bộ tệp/thư mục bên trong ZIP lên thư mục gốc của repository, rồi Commit. Tại thư mục gốc phải thấy package.json, server.mjs, .node-version, worker/ và scripts/.
3. Mở https://dashboard.render.com/ → New → Web Service. Kết nối GitHub và chọn repository.
4. Chọn Language/Runtime: Node; Branch: main; Root Directory: để trống; Build Command: `npm ci && npm run build`; Start Command: `npm start`; Instance Type: Free (hoặc trả phí).
5. Deploy. Khi trạng thái Live, sao chép URL *.onrender.com và gửi bạn bè. Người chơi tạo phòng, gửi mã phòng hoặc link mời.

Có thể dùng New → Blueprint với render.yaml thay cho cấu hình thủ công, nếu phù hợp.

## Chạy máy cá nhân
Cần Node.js 22.13+ (khuyến nghị 22.16.0) hoặc Node 24.
```sh
npm ci
npm run build
npm test
npm start
```
Mở http://localhost:10000.

## Nội dung
- 1.000 mục có ảnh nguồn Wikimedia Commons, tên và đáp án rút gọn. Hình ảnh tải từ nguồn internet (không phải bộ ảnh offline).
- 20 câu/ván; 60 giây/câu; 60 ô 10x6 che kín ảnh, mở 1 ô/giây.
- Điểm giảm 1000 về 0. Enter để gửi; sai cho thử lại. Không đoán tỉnh.
- Phòng 2–50 người. Bảng điểm, chủ phòng, avatar, lịch sử không lặp địa danh trong cùng phòng cho đến hết kho.
- Máy chủ lưu phòng vào SQLite. Render Free có thể ngủ khi không có lưu lượng và mất dữ liệu cục bộ lúc khởi động lại, redeploy hoặc spin-down. Với dịch vụ trả phí có persistent disk, đặt DATA_DIR vào thư mục đĩa gắn ngoài nếu cần giữ phòng lâu dài.
- Kiểm tra logic đã thực hiện mô phỏng đủ 50 người; không khẳng định đo tải 50 thiết bị thật. Ảnh có thông tin giấy phép, nhưng chưa duyệt trực quan từng ảnh. Nguồn ảnh được hiển thị sau đáp án.

Không cần biến môi trường bí mật; không đưa dữ liệu trong thư mục data/ lên GitHub.
