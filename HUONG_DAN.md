# Hướng dẫn STRONGER EDIT

Viết theo bản 1.0.20. [Tải app bản mới nhất](https://github.com/nhattuan431018/stronger-edit/releases/latest/download/StrongerEdit.zip)

<ul>
<li><a href="#cai">Cài đặt</a></li>
<li><a href="#quytrinh">Làm một video từ đầu tới cuối</a></li>
<li><a href="#doc">Mở dự án bằng Google Doc</a></li>
<li><a href="#tai">Tải video</a></li>
<li><a href="#yt">Đăng nhập YouTube</a></li>
<li><a href="#cmt">Chụp comment</a></li>
<li><a href="#voice">Voice và file kịch bản</a></li>
<li><a href="#cat">Cắt trong Premiere</a></li>
<li><a href="#sub">Làm phụ đề</a></li>
<li><a href="#loi">Lỗi hay gặp</a></li>
<li><a href="#capnhat">Cập nhật bản mới</a></li>
<li><a href="#go">Gỡ cài đặt</a></li>
</ul>

<h2 id="cai">Cài đặt</h2>
<p>Cần Windows 10 hoặc 11 bản 64-bit và có mạng. Máy không cần có sẵn Python hay .NET. Muốn cắt video thì máy phải có Premiere Pro.</p>
<ol>
<li>Nếu nhận file zip thì bấm chuột phải, chọn giải nén ra trước.</li>
<li>Chạy <b>2. Cài đặt STRONGER EDIT.exe</b>. Windows có thể hiện cảnh báo vì bộ cài chưa mua chữ ký: bấm <b>More info</b> rồi <b>Run anyway</b>.</li>
<li>Bấm <b>Cài đặt</b>. Xong sẽ có biểu tượng STRONGER EDIT ngoài desktop.</li>
<li>Mở app. Máy còn thiếu phần nào thì app hiện màn dưới đây, bấm nút vàng để tải.</li>
</ol>
<img alt="Màn cài đặt lần đầu, liệt kê bốn chức năng và dung lượng cần tải" src="huong-dan/cai.png">
<ul>
<li>Máy chưa có gì thì tải tối đa khoảng 5,7 GB, phần lớn là phụ đề. Phần nào xong thì dùng được phần đó ngay.</li>
<li>Mất mạng hoặc tắt app giữa chừng thì lần sau tải tiếp, không tải lại từ đầu.</li>
<li>Máy đã có sẵn đồ của tool cũ thì app nhận ra và dùng lại.</li>
<li>Muốn để dữ liệu ở ổ khác thì bấm <b>Đổi chỗ cài</b> trước khi tải.</li>
</ul>

<h2 id="quytrinh">Làm một video từ đầu tới cuối</h2>
<ol>
<li><b>Dán link Google Doc</b> và chọn thư mục của ngày. App tự tải video và chụp comment.</li>
<li><b>Làm voice</b> ở tool riêng, bỏ file vào thư mục <code>voice</code>. Đủ voice và video thì app báo.</li>
<li><b>Mở project của ngày trong Premiere</b>, sang app bấm <b>Gửi sang Premiere</b>.</li>
<li><b>Xem lại bảng</b> trong Premiere rồi bấm <b>Dựng lên timeline</b>.</li>
<li>Dựng xong, render ra MP3 hoặc MP4 rồi <b>kéo vào mục Phụ đề</b>.</li>
</ol>
<p>Không làm theo dự án cũng được: bốn mục bên trái đều dùng riêng được.</p>

<h2 id="doc">Mở dự án bằng Google Doc</h2>
<img alt="Màn mở dự án mới với ô dán link doc và ô thư mục của ngày" src="huong-dan/main.png">
<ol>
<li>Trong Google Doc, bấm Chia sẻ và để <b>Bất kỳ ai có đường liên kết</b> đều xem được.</li>
<li>Dán link vào ô đầu, chọn thư mục của ngày, ví dụ <code>D:\VIDEO\THANG 12\26.12</code>.</li>
<li>Bấm <b>Đọc doc</b>.</li>
</ol>
<p>App chia mỗi thứ vào một thư mục con. Tên các thư mục này đổi được trong Cài đặt.</p>
<pre>26.12\
   source\    video tải về: 26.12 (1).mp4, 26.12 (2).mp4
   cmt\       ảnh comment: video_01_01.png
   voice\     voice bỏ vào đây: 26.12 (1).mp3, 26.12 (2).mp3
   product\   project Premiere, file render, phụ đề
   26.12.txt  kịch bản voice, mỗi đoạn một câu</pre>
<img alt="Màn dự án cho biết đã tải mấy video, chụp mấy comment, còn thiếu voice nào" src="huong-dan/duan.png">
<p>Doc vừa sửa thì bấm <b>Đọc lại doc</b>. Muốn đổi sang ngày khác thì bấm vào ô dự án ở góc trái.</p>

<h2 id="tai">Tải video</h2>
<h3>Video trong doc</h3>
<p>App tự tải và tự đặt tên theo ngày và số thứ tự trong doc. Đừng đổi tên các file này, vì phần cắt dựa vào số đó để biết video nào.</p>
<img alt="Danh sách video trong doc đang tải" src="huong-dan/tai.png">
<h3>Link riêng</h3>
<p>Bấm <b>Dán link riêng</b> để tải video YouTube hoặc TikTok bất kỳ. Mỗi dòng một link. App lấy tên video trước, sửa tên file nếu cần rồi mới bấm tải.</p>
<img alt="Màn dán link riêng với một video sẵn sàng tải" src="huong-dan/rieng.png">

<h2 id="yt">Đăng nhập YouTube</h2>
<p><b>Bình thường không cần.</b> Phần lớn video công khai tải được luôn, không cần đăng nhập hay cookie. Chỉ đăng nhập khi app báo <b>YouTube đòi đăng nhập</b>, thường gặp ở video giới hạn tuổi hoặc khi YouTube nghi máy là bot.</p>
<img alt="Mục Tài khoản YouTube và File cookie dự phòng trong Cài đặt" src="huong-dan/yt.png">
<ol>
<li>Vào <b>Cài đặt</b>, ở mục Tài khoản YouTube bấm <b>Đăng nhập</b>. Video đang bị lỗi này cũng có sẵn nút <b>Đăng nhập YouTube</b> ngay bên cạnh.</li>
<li>App mở một cửa sổ Edge hoặc Chrome riêng, tách khỏi trình duyệt bạn hay dùng. Đăng nhập Google ở đó như bình thường.</li>
<li>Đăng nhập xong, cửa sổ chuyển tới kênh Blender rồi tự đóng. Kênh này chỉ là dấu hiệu để app biết đã xong. Cửa sổ không tự đóng thì đóng tay.</li>
<li>App hiện <b>Đã đăng nhập</b> và tự tải lại các video bị lỗi vì chưa đăng nhập.</li>
</ol>
<blockquote>
<ul>
<li><b>Nên dùng tài khoản phụ.</b> YouTube có thể hạn chế tài khoản dùng để tải nhiều video.</li>
<li>Mật khẩu chỉ gõ trên trang của Google, app không thấy. App giữ phiên đăng nhập trên máy này.</li>
<li>Muốn bỏ thì bấm <b>Đăng xuất</b>, app xóa phiên đã lưu.</li>
</ul>
</blockquote>
<h3>Dùng file cookie, khi không đăng nhập được</h3>
<p>Ở mục <b>File cookie dự phòng</b>, bấm <b>Chọn file</b> rồi chọn file cookie YouTube dạng <code>.txt</code> hoặc <code>.json</code> đã xuất từ trình duyệt. App chỉ dùng file này khi chưa đăng nhập.</p>
<p>Ai có file cookie thì vào được tài khoản đó, nên đừng gửi file này cho người khác. Hết dùng thì bấm <b>Bỏ</b>.</p>

<h2 id="cmt">Chụp comment</h2>
<p>Có dự án thì app tự chụp các comment ghi trong doc. Muốn chụp doc khác thì dán link vào khung bên phải.</p>
<p>Trong bảng của doc, ô bên trái ghi <b>CMT khán giả</b>, <b>CMT khán giả + Cảm nhận cá nhân</b> hay <b>Bình luận của khán giả</b> đều được. Dòng đầu là câu dẫn nên app bỏ qua. Ô có thêm phần cảm nhận thì để mỗi comment trong ngoặc kép, app không chụp nhầm câu cảm nhận ở cuối.</p>
<img alt="Màn chụp comment, một comment không tìm thấy và các ảnh đã chụp" src="huong-dan/cmt.png">
<ul>
<li><b>App tìm thế nào:</b> tìm theo thứ tự YouTube đưa ra, rồi mở các câu trả lời, rồi xếp Mới nhất tìm thêm lượt nữa. Video đông bình luận có thể mất vài phút, bấm <b>Dừng</b> lúc nào cũng được.</li>
<li><b>Vẫn không thấy comment:</b> bấm <b>Mở video</b>, tìm comment đó, bấm vào <b>giờ đăng</b> của nó (ví dụ 2 tháng trước) rồi copy link trên thanh địa chỉ. Dán link vào ô, bấm <b>Tìm lại</b>, app chụp thẳng comment đó. Sửa chữ trong ô cho khớp rồi tìm lại cũng được.</li>
<li><b>Dán link mà vẫn báo không thấy:</b> comment đã bị xóa hoặc bị ẩn. Bấm <b>Bỏ qua</b>.</li>
<li><b>Doc vừa sửa:</b> bấm <b>Đọc lại doc, chụp lại</b>. App đọc nội dung mới nhất rồi chụp lại hết, ảnh của dòng đã bỏ không lẫn vào. Đổi cỡ ảnh cũng bấm nút này.</li>
<li><b>Comment nhiều dòng:</b> trong doc xuống dòng bao nhiêu lần thì app vẫn chụp một ảnh.</li>
<li><b>Đưa ảnh vào Premiere:</b> lúc bấm Gửi sang Premiere, mọi ảnh trong thư mục comment tự đi kèm, gồm cả ảnh bạn tự chụp bù. Chụp xong sau khi đã dựng thì bấm <b>Đưa ảnh vào Premiere</b> ngay trong màn này.</li>
</ul>
<h3>Khung quanh comment</h3>
<p>Bấm <b>Đổi khung</b> trong màn chụp comment. Khung tự co theo comment ngắn hay dài.</p>
<img alt="Màn chọn khung: mẫu có sẵn bên trái, xem thử ở giữa, bảng màu và thanh kéo bên phải" src="huong-dan/khung.png">
<ul>
<li>Chọn một mẫu, rồi kéo bảng màu hoặc gõ mã màu, ví dụ <code>#F7C948</code>. Kéo thanh để đổi độ dày, bo góc và khoảng trống quanh chữ.</li>
<li>Bấm <b>Dùng khung này</b>: ảnh đang có đổi theo luôn, không phải chụp lại. Các lần chụp sau cũng dùng khung đó.</li>
<li>Đổi nền trắng sang tối hoặc ngược lại thì app phải chụp lại, app hỏi trước khi làm.</li>
<li>Ảnh có khung là PNG nền trong suốt, đặt đè lên video được ngay.</li>
</ul>

<h2 id="voice">Voice và file kịch bản</h2>
<p>App đếm voice theo số trong tên file. Tên kiểu nào cũng được, miễn có số thứ tự: <code>26.12 (1).mp3</code>, <code>Voice_001.wav</code>, <code>1.mp3</code>. Thư mục voice cũng không cần đặt tên là <code>voice</code>, app tự tìm trong thư mục của ngày. App tìm sai thì bấm <b>Đổi thư mục</b>.</p>
<blockquote>
<p><b>Số voice khác số câu trong doc</b>, ví dụ doc có thêm comment nên đếm ra 105 câu mà chỉ có 97 voice:</p>
<ul>
<li>Có file kịch bản đã dùng làm voice thì để file <code>.txt</code> đó vào thư mục của ngày hoặc thư mục voice. Tên gì cũng được, app nhận theo nội dung. Đây là cách chính xác nhất.</li>
<li>Không có thì vào Cắt Premiere, bấm <b>Voice đủ rồi, dùng 97 file này</b>. Extension so độ dài từng file voice để biết câu nào không có voice.</li>
<li>Trong Premiere, mở mục <b>Câu nào có voice</b> để xem lại. Sai câu nào thì chọn lại <b>có voice</b>, <b>không có voice</b> hoặc <b>chung câu trên</b>.</li>
</ul>
</blockquote>
<h3>Voice là một file dài, hoặc vài file dài</h3>
<ol>
<li>Bỏ file đó vào thư mục của ngày hoặc thư mục voice, tên gì cũng được. Bài bị chia thành vài file thì đánh số ở cuối tên, như <code>3.1-1</code>, <code>3.1-2</code>, <code>3.1-3</code>. App tự nối đúng thứ tự thành một bài rồi mới cắt.</li>
<li>Vào <b>Cắt Premiere</b>, bấm <b>Cắt theo kịch bản</b>, nhiều file thì nút ghi <b>Nối rồi cắt theo kịch bản</b>. App không tự thấy file thì bấm <b>Chọn file voice</b>, giữ Ctrl để chọn nhiều file.</li>
<li>App nghe cả file, dò từng câu trong doc rồi cắt vào thư mục <code>voice đã cắt</code>, mỗi câu một file. File gốc giữ nguyên.</li>
<li>Xem kết quả: câu nào trong doc không thấy đọc, chỗ nào đọc mà doc không có, voice nào nên nghe lại. Bấm ▶ để nghe thử ngay trong app.</li>
<li><b>Nghỉ giữa hai câu:</b> nhập số tùy ý, tính theo giây hoặc mili giây. Quãng nghỉ được lấp sẵn vào cuối từng file, nên các voice nằm sát nhau trên timeline mà nghe vẫn có chỗ nghỉ. Cắt xong muốn đổi thì sửa số rồi bấm <b>Áp dụng</b>, app không phải nghe lại.</li>
<li>Đủ video thì bấm <b>Gửi sang Premiere</b> như bình thường. Đã dựng timeline rồi mới đổi quãng nghỉ thì phải dựng lại.</li>
</ol>
<img alt="App thấy một file voice dài và mời cắt theo kịch bản" src="huong-dan/voicedai.png" width="498">
<p>Phần này dùng chung máy nghe với Phụ đề, nên chức năng Phụ đề phải cài xong. Có card NVIDIA thì bài 13 phút mất khoảng 4 phút, máy không có card thì lâu hơn nhiều. Chỉ dùng được với voice tiếng Anh.</p>
<p>Chưa có file kịch bản thì bấm <b>Lưu kịch bản voice</b> ở màn dự án, app lấy từ doc ra, mỗi đoạn một câu.</p>

<h2 id="cat">Cắt trong Premiere</h2>
<h3>Cài extension, chỉ làm một lần</h3>
<ol>
<li>Vào mục <b>Cắt Premiere</b>, bấm <b>Cài vào Premiere</b>.</li>
<li>Lưu project, tắt hẳn Premiere rồi mở lại.</li>
<li>Trong Premiere, mở <b>Window &gt; Extensions &gt; STRONGER EDIT</b>.</li>
</ol>
<img alt="Màn cài extension vào Premiere" src="huong-dan/ext.png">
<h3>Mỗi lần cắt</h3>
<ol>
<li>Mở project của ngày. File project nên nằm trong thư mục của ngày, ví dụ trong <code>product</code>.</li>
<li>Mở sequence cần dựng, để trống phần voice và video. Đóng các project khác.</li>
<li>Trong app bấm <b>Gửi sang Premiere</b>. Voice, video và ảnh comment tự được import, ảnh nằm trong bin <code>cmt</code>. File đã có thì không import lại.</li>
<li>Sang Premiere xem bảng: thứ tự voice, mốc video, bài nhạc. Sửa được ngay trong bảng.</li>
<li>Dòng đỏ là dòng có lỗi. Mốc viết sai thì gõ lại ngay trong ô, không cần dòng đó thì bấm <b>✕</b>. Bấm nhầm thì bấm <b>Hoàn tác</b>.</li>
<li>Hết dòng đỏ thì bấm <b>Dựng lên timeline</b>. Đừng bấm gì trong Premiere cho tới khi báo xong.</li>
</ol>
<img alt="Màn cắt Premiere khi đã đủ voice và video" src="huong-dan/cat.png">
<blockquote>
<p>Muốn có nhạc nền thì project phải có sẵn bin nhạc. Trước khi dựng, extension lưu một bản project vào thư mục <code>sao luu tool</code> cạnh file project.</p>
</blockquote>

<h2 id="sub">Làm phụ đề</h2>
<ol>
<li>Kéo file đã render vào, hoặc bấm <b>Chọn file</b>. Thêm nhiều file cùng lúc được.</li>
<li>Đang mở Premiere thì chọn <b>Nhẹ máy</b>, không thì chọn <b>Nhanh</b>.</li>
<li>Bấm <b>Bắt đầu làm</b>. File <code>.srt</code> nằm ở thư mục ghi trong ô Lưu vào.</li>
<li>Cứ làm việc khác. Xong thì góc màn hình hiện thông báo: bấm vào để mở app, hoặc bấm <b>Mở thư mục</b> để lấy file.</li>
</ol>
<img alt="Màn làm phụ đề với một file đang chờ" src="huong-dan/sub.png">
<p>Máy có card NVIDIA thì chạy nhanh. Không có thì vẫn làm được nhưng chậm hơn nhiều. Video hơn một tiếng rưỡi mất khoảng 10 đến 12 phút với card NVIDIA RTX 3060.</p>
<h3>Dấu nháy và chữ I</h3>
<p>Phụ đề dùng sẵn dấu nháy cong (That’s, don’t) nên đổi preset trong Premiere vẫn đúng dấu. Chữ I đứng riêng luôn viết hoa. File phụ đề làm từ bản cũ không tự đổi, muốn có thì làm lại.</p>
<h3>Máy lag thì tạm ngưng</h3>
<p>Đang làm phụ đề mà cần edit cho mượt thì bấm <b>Tạm ngưng</b>. Lúc nào rảnh bấm <b>Làm tiếp</b>, app chạy tiếp đúng chỗ đang dở.</p>
<ul>
<li>Đừng đóng app khi đang ngưng, đóng là phải làm lại file đó từ đầu.</li>
<li>Lúc ngưng app vẫn giữ khoảng 3 GB bộ nhớ card đồ họa. Card ít bộ nhớ mà Premiere vẫn nặng thì bấm <b>Dừng</b>, sau đó làm lại từ đầu.</li>
</ul>
<h3>Đối chiếu với phụ đề YouTube</h3>
<p>Mở dự án của ngày là app tự lấy phụ đề YouTube của các video nguồn trong doc và lưu trên máy. Lúc làm phụ đề, app dùng nó để tìm câu bị sót. Vì vậy nên mở đúng dự án của ngày trước khi làm phụ đề. Không có dự án nào thì vẫn làm được, chỉ là không có phần đối chiếu.</p>
<h3>File nghe lại</h3>
<p>Có chỗ máy chưa chắc thì cạnh file <code>.srt</code> có thêm file <code>nghe lại.txt</code>, ghi phút giây từng chỗ. Mở ra, nghe lại đúng những chỗ đó rồi sửa. Cũng nên xem lại tên người và chỗ nói lầm bầm.</p>

<h2 id="loi">Lỗi hay gặp</h2>
<table>
<tr><th>Hiện tượng</th><th>Cách xử lý</th></tr>
<tr><td>Không đọc được doc</td><td>Kiểm tra doc đã để ai có link cũng xem được chưa.</td></tr>
<tr><td>Tải video bị lỗi</td><td>Vào Cài đặt, bấm <b>Cập nhật</b> ở mục Bộ tải yt-dlp rồi thử lại. Nếu báo YouTube đòi đăng nhập thì làm theo mục <a href="#yt">Đăng nhập YouTube</a>.</td></tr>
<tr><td>Video tải về chỉ có 360p hoặc 480p</td><td>Cập nhật app, xóa file cũ trong thư mục <code>source</code> rồi tải lại, vì còn file cũ thì app coi như đã tải xong. Vẫn thấp thì mở <code>%APPDATA%\Recorded</code>, gửi file <code>nhat-ky-tai.txt</code> cho người làm app. File đó không chứa mật khẩu. Video gốc trên YouTube chỉ có bản thấp thì không tải nét hơn được.</td></tr>
<tr><td>Bấm mở app mà không thấy gì</td><td>Bản 1.0.18 trở xuống có lúc đóng rồi vẫn chạy ngầm. Mở Task Manager, chọn <b>StrongerEdit.exe</b>, bấm <b>End task</b> rồi mở lại app và cập nhật. Từ bản 1.0.19 app tự xử lý.</td></tr>
<tr><td>Không thấy STRONGER EDIT trong menu Extensions</td><td>Tắt hẳn Premiere rồi mở lại. Vẫn không thấy thì vào Cắt Premiere, bấm <b>Cài lại</b>.</td></tr>
<tr><td>Nút Gửi sang Premiere bị mờ</td><td>Trong Premiere phải đang mở project và mở bảng STRONGER EDIT.</td></tr>
<tr><td>Làm phụ đề xong mà không thấy thông báo</td><td>Tắt chế độ <b>Do not disturb</b> của Windows. Rồi vào Settings > System > Notifications, bật STRONGER EDIT.</td></tr>
<tr><td>Số câu và số voice lệch nhau</td><td>Mở mục <b>Câu nào có voice</b> trong bảng ở Premiere, xem lại các câu bị gạch ngang. Xem thêm phần <a href="#voice">Voice và file kịch bản</a>.</td></tr>
<tr><td>Báo project không nằm trong thư mục ngày</td><td>Mở đúng project của ngày. Nếu đúng là project đó nhưng lưu ở chỗ khác thì bấm <b>Đúng project này, vẫn gửi</b>.</td></tr>
<tr><td>Báo sequence không thuộc project</td><td>Đang mở nhiều project cùng lúc. Đóng bớt, chỉ để project cần dựng.</td></tr>
<tr><td>Timeline đã có voice hoặc video</td><td>Extension chỉ dựng vào timeline chưa cắt. Dựng dở thì dùng File &gt; Revert, sau đó bấm <b>Đọc content</b>. Revert bỏ hết những gì chưa lưu.</td></tr>
<tr><td>Dừng ở bước nào đó khi đang dựng</td><td>Chụp lại dòng chữ đỏ trong bảng và gửi cho người làm app.</td></tr>
</table>

<h2 id="capnhat">Cập nhật bản mới</h2>
<p>Từ bản 1.0.9, mỗi lần mở app tự kiểm tra bản mới. Có thì hiện thông báo ở đầu màn hình.</p>
<ol>
<li>Bấm <b>Cập nhật</b>. App tự tải, tự cài rồi mở lại. Đang tải video hay làm phụ đề dở thì app chờ xong mới cài.</li>
<li>Extension cũng tự lên bản mới. Đang mở Premiere thì lưu project, tắt hẳn Premiere rồi mở lại.</li>
</ol>
<p>Bấm <b>Để sau</b> thì lần mở app tới sẽ hỏi lại. Muốn tự kiểm tra thì vào <b>Cài đặt</b>, bấm <b>Kiểm tra bản mới</b>. Dự án, cài đặt và dữ liệu đã tải vẫn còn.</p>
<blockquote>
<p><b>Máy đang dùng bản 1.0.8 trở xuống</b> phải cập nhật bằng tay một lần: đóng app, chạy file <b>4. Update</b>, rồi mở app.</p>
</blockquote>

<h2 id="go">Gỡ cài đặt</h2>
<ol>
<li>Đóng app và tắt Premiere.</li>
<li>Chạy <b>3. Gỡ cài đặt STRONGER EDIT.exe</b>. Không còn file đó thì mở Start Menu, tìm <b>Gỡ STRONGER EDIT</b>.</li>
<li>Khi được hỏi có xóa sạch dữ liệu không, chọn theo bảng dưới.</li>
</ol>
<table>
<tr><th>Chọn</th><th>Kết quả</th></tr>
<tr><td>No</td><td>Gỡ app và extension. Giữ cài đặt và đồ đã tải, lần sau cài lại khỏi tải.</td></tr>
<tr><td>Yes</td><td>Xóa thêm danh sách dự án gần đây, cài đặt, đăng nhập YouTube trong app và đồ app đã tải về.</td></tr>
</table>
<p>Cả hai cách đều <b>không xóa</b> video, ảnh comment, voice, phụ đề và project của bạn.</p>
