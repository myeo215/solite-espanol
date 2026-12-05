SOLITE ESPAÑOL — THƯ MỤC TRIỂN KHAI WEB
=======================================

Thư mục này đã sẵn sàng để đưa lên mạng. Đừng đổi tên file index.html,
vì mọi dịch vụ hosting đều tìm đúng tên đó làm trang chủ.

Gồm có:
  index.html                 trang web, chứa toàn bộ ứng dụng và dữ liệu
  manifest.webmanifest       thông tin để cài lên màn hình chính điện thoại
  sw.js                      service worker, giúp mở được khi không có mạng
  icon-192.png               icon 192 px
  icon-512.png               icon 512 px
  icon-maskable-512.png      icon cho Android (dạng bo tròn)
  apple-touch-icon.png       icon cho iPhone và iPad
  favicon-32.png             icon nhỏ trên tab trình duyệt


CÁCH 1 — NETLIFY DROP (nhanh nhất, khoảng hai phút)
---------------------------------------------------
1. Giải nén thư mục này ra máy.
2. Mở trang  https://app.netlify.com/drop
3. Kéo nguyên THƯ MỤC (không phải từng file) thả vào khung trên trang.
4. Chờ vài giây, Netlify cấp cho bạn một địa chỉ dạng
   https://ten-ngau-nhien.netlify.app  — gửi link này là ai cũng mở được.
5. Đăng ký tài khoản Netlify miễn phí để giữ link lâu dài. Nếu không đăng
   nhập, trang có thể bị xóa sau một thời gian ngắn.
6. Muốn đổi tên link: vào Site configuration > Change site name, rồi đặt
   ví dụ  solite-espanol  để thành  https://solite-espanol.netlify.app


CÁCH 2 — GITHUB PAGES (ổn định, miễn phí lâu dài)
--------------------------------------------------
1. Đăng nhập GitHub, bấm New repository. Đặt tên  solite-espanol,
   chọn Public, bấm Create repository.
2. Trong repo vừa tạo, bấm Add file > Upload files.
3. Kéo TẤT CẢ các file trong thư mục này vào (index.html, sw.js,
   manifest.webmanifest và các file icon), rồi bấm Commit changes.
4. Vào Settings > Pages. Mục Source chọn Deploy from a branch,
   branch chọn  main, thư mục chọn  / (root), bấm Save.
5. Chờ một đến hai phút. Link sẽ là
   https://TEN-GITHUB-CUA-BAN.github.io/solite-espanol/


SAU KHI CÓ LINK
---------------
- Trên điện thoại: mở link, rồi chọn "Thêm vào màn hình chính"
  (Android: menu ba chấm; iPhone: nút chia sẻ). Từ đó nó chạy như một ứng
  dụng riêng, toàn màn hình, và mở được cả khi không có mạng.
- Mỗi người mở link sẽ có tiến độ, điểm số và sổ từ riêng, vì dữ liệu
  nằm trong trình duyệt của từng máy chứ không nằm trên máy chủ.
- Nếu đổi máy hoặc đổi trình duyệt, dùng nút "Tạo mã sao lưu" trong
  Mi Libreta để mang tiến độ theo.


KHI BẠN CẬP NHẬT NỘI DUNG
-------------------------
Chỉ cần tải lại file index.html mới lên (Netlify thì thả lại thư mục,
GitHub thì upload đè). Service worker được đặt ở chế độ ưu tiên mạng cho
trang chính, nên người dùng sẽ nhận bản mới ngay lần mở kế tiếp.

Nếu bạn sửa cả sw.js, hãy đổi dòng  const VERSION = 'solite-v1';
thành  'solite-v2'  để các máy cũ dọn sạch bộ nhớ đệm cũ.
