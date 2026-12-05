SOLITE ESPAÑOL — THƯ MỤC TRIỂN KHAI WEB
=======================================

Thư mục này đã sẵn sàng để đưa lên mạng. Đừng đổi tên file index.html,
vì mọi dịch vụ hosting đều tìm đúng tên đó làm trang chủ.

Bản này có bảy mục: Lộ trình, Chia động từ, Kho diễn đạt, Luyện Nghe,
Luyện Nói, Đọc Báo và Phòng thực hành.

LUYỆN NGHE, KHO DIỄN ĐẠT VÀ TRANH LUẬN (bản mới)
Luyện Nghe được thiết kế lại theo cấp A1–C1 với 34 bài (hội thoại, bản tin,
phỏng vấn, thông báo, tin nhắn thoại, độc thoại). Mỗi bài mới đi qua bốn
bước: chuẩn bị từ khóa, nghe lần 1 lấy ý chính, nghe lần 2 trả lời chi tiết
và phần sau khi nghe (từ vựng, mẹo, câu hỏi tự nói). Tab Podcast gồm loạt
"Café con acento" 6 tập do ứng dụng tự soạn, đọc bằng giọng máy; tab Podcast
thật chỉ là thư mục liên kết tới 8 chương trình có thật, mở trên trang của họ.
Kho diễn đạt nay có 338 mục; ô tìm kiếm nhận cả dạng chia của động từ, gõ
không dấu và gõ nghĩa tiếng Việt. Luyện Nói có thêm chế độ Tranh luận (từ
B1): chọn phe, 3 hiệp, máy dò luận điểm và từ nối. Mọi hội thoại, tập
podcast và số liệu mẫu là nội dung tự soạn, không phải bản tin hay thống kê
thật; máy chỉ đối chiếu từ khóa nên ngữ pháp và độ thuyết phục vẫn do bạn tự chấm.

LUYỆN NÓI THEO CẤP A1–C1 (bản mới)
Mục Luyện Nói không chỉ còn phần đọc theo để tập phát âm. Chọn cấp từ A1
đến C1, rồi luyện diễn đạt ý của mình qua các dạng bài: nhập vai theo tình
huống, nói theo đề (có giờ chuẩn bị và hẹn giờ), hỏi - đáp như với giám
khảo, mô tả số liệu, tóm tắt một bài rồi nêu ý kiến (có chế độ nghe, ẩn
chữ như khi phiên dịch), khung câu theo chức năng giao tiếp và thi thử.
Máy dò ý chính, thời lượng, từ nối và lặp từ; ngữ pháp và độ tự nhiên thì
người học tự chấm theo bảng tiêu chí. Số liệu trong các biểu đồ và các bài
đọc ngắn là nội dung tự soạn để luyện, không phải thống kê hay báo thật.
Phần ghi âm cần micro và trình duyệt hỗ trợ nhận giọng nói (Chrome, Edge);
nếu không có, bạn tự bấm giờ rồi gõ lại phần đã nói.

CHIA ĐỘNG TỪ VÀ TỪ ĐIỂN (bản mới)
Mục Chia động từ cho gõ bất kỳ động từ hay dạng chia nào (tuviéramos,
vuelvo, dímelo...) và ra bảng đủ 18 thì, mệnh lệnh, dạng không ngôi, vos
và động từ phản thân. Từ điển cài sẵn có khoảng 24.000 từ và 8.400 động
từ, lấy từ Wiktionary (giấy phép CC BY-SA, nghĩa tiếng Anh). Các nút tra
thêm trên Wiktionary, dịch máy sang tiếng Việt và mở RAE / WordReference /
Linguee cần có mạng. RAE không có API công khai nên chỉ mở bằng liên kết.

Mục Đọc Báo có thêm tab "Tin hôm nay" lấy tin thật từ báo Tây Ban Nha.
Tab đó cần một Cloudflare Worker nhỏ, hướng dẫn nằm ở hai file gửi riêng
là worker.js và HUONG-DAN-WORKER.txt. KHÔNG upload hai file đó lên GitHub
Pages: chúng chạy trên Cloudflare, không thuộc về trang web này. Nếu bạn
bỏ qua phần đó thì web vẫn chạy đủ, chỉ riêng tab Tin hôm nay hiện lời
nhắc cài đặt.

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
3. Mở thư mục đã giải nén, chọn TẤT CẢ các file BÊN TRONG nó
   (index.html, sw.js, manifest.webmanifest và các file icon) rồi kéo
   vào khung upload. Đừng kéo cả thư mục cha: index.html phải nằm ngay
   ngoài cùng của repo, nếu không link sẽ báo lỗi 404.
   Xong thì bấm Commit changes.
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

Nếu bạn tự sửa sw.js, hãy tăng số ở dòng  const VERSION = 'solite-vN';
lên một số lớn hơn, để các máy cũ dọn sạch bộ nhớ đệm cũ. Mỗi lần mình gửi
bản mới thì mình đã tăng sẵn, bạn không phải làm gì.

Nếu mở link mà vẫn thấy bản cũ: trên máy tính bấm Ctrl+Shift+R, trên
điện thoại đóng hẳn tab rồi mở lại.


MICRO Ở MỤC LUYỆN NÓI
---------------------
Nút ghi âm dùng chức năng nhận giọng nói của trình duyệt. Nó chỉ chạy khi
trang mở qua địa chỉ https, nên khi web đã lên Netlify hoặc GitHub Pages
là dùng được. Chrome và Edge hỗ trợ tốt nhất; Safari và Firefox có thể
không có. Nếu mở thẳng file index.html trên máy (địa chỉ bắt đầu bằng
file://) thì micro thường bị chặn — khi đó dùng "Chế độ tự kiểm" ngay
trong mỗi câu: đọc to rồi gõ lại, máy vẫn chấm điểm như thường.

Lần đầu bấm ghi âm, trình duyệt sẽ hỏi quyền dùng micro; phải bấm Cho phép.
