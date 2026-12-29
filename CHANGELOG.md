# Changelog

## v0.3.2 — 2026-12-29

**Tài khoản Muse**
- Thêm Đặt lại Muse, trong menu của từng tài khoản hoặc khi tích chọn nhiều tài khoản. Muse xoá vĩnh viễn chat, file (cả video chưa tải về) và nhiệm vụ trên muse.ai, không lấy lại được. Phim và ảnh đã tải về máy vẫn còn. Tài khoản đang có việc được bỏ qua.
- Tài khoản bị Muse chặn tạo video theo quốc gia hoặc khu vực được ghi là Cần đặt lại Muse và không nhận việc nữa, cảnh đang làm chuyển sang tài khoản khác. Nếu bị ghi nhầm thì chọn Cho gửi lại trong menu của tài khoản.
- Thêm nút hình quả địa cầu ở từng dòng để mở muse.ai trong cửa sổ trình duyệt riêng, đăng nhập sẵn bằng tài khoản đó.

## v0.3.1 — 2026-12-28

**Tài khoản Muse**
- Xuất nhiều tài khoản một lúc ra một file: tích chọn các tài khoản rồi bấm Xuất, hoặc không chọn dòng nào để xuất mọi tài khoản đang hiện trong bộ lọc. Sang máy khác bấm Nhập tài khoản rồi chọn file đó.
- File có cookie đăng nhập, ai có file đều vào được các tài khoản, nên hãy giữ kín.

## v0.3.0 — 2026-12-28

**Claude xem và sửa từng cảnh**
- Bấm vào một cảnh đã quay, chọn Claude xem và sửa. Claude xem hình của cảnh đó cùng cảnh liền trước, liền sau và ảnh nhân vật. Thấy lỗi thì viết lại lệnh và quay lại (tốn một video), không thấy lỗi thì giữ nguyên.
- Ghi lỗi vào ô ghi chú trước khi bấm thì Claude kiểm tra đúng lỗi đó.

**Tài khoản Muse**
- Tài khoản đã hết hạn mức hoặc hết giây video thì không gửi gì nữa, kể cả ảnh, và mở lại chương trình vẫn nhớ. Vừa nạp thêm thì bấm Kiểm tra, hoặc chọn Cho gửi lại trong menu của tài khoản.
- Thêm nút xoá ở từng dòng tài khoản.

**Sửa lỗi**
- Không nối được máy Muse (Máy ảo không thức dậy) thì ảnh và cảnh chuyển sang tài khoản khác, không báo "Không tạo được" và không phải chờ lâu mới thử lại.

## v0.2.9 — 2026-12-28

**Đóng phim ngay**
- Đóng phim hoặc đóng cả ô không còn phải bấm Dừng rồi chờ: phim đang chạy dừng và đóng luôn. Ảnh, cảnh đang tạo dở trên Muse vẫn tính hạn mức nhưng không lấy về nữa.

**Quay lại theo ghi chú**
- Nhân vật, bối cảnh, đồ vật bạn thêm vào cảnh qua ghi chú giờ được gửi kèm ảnh tham chiếu, không còn bị lệch mặt vì chỉ tả bằng chữ. Chỉ cần viết tên trong ghi chú.
- Cảnh đã bị lệch mặt từ trước: ghi chú lại rồi bấm Quay lại theo ghi chú.

**Sửa lỗi**
- Muse trục trặc tạm thời lúc nhận ảnh mẫu (Lỗi gửi: HTTP 502) thì cảnh tự gửi lại, không báo "Không tạo được" ngay.

## v0.2.8 — 2026-12-28

**Xem video đang tạo trên Muse**
- Bấm vào cảnh đang tạo sẽ thấy mục **Lệnh trên Muse**: tài khoản nào đang tạo, mã lệnh và đã chờ mấy phút.
- Nút **Mở trình duyệt** mở muse.ai trong cửa sổ Chrome (hoặc Edge) riêng, đăng nhập sẵn đúng tài khoản đó để xem vì sao lâu. Chỉ nên xem, đừng đăng xuất trong cửa sổ này.

**Video bị treo**
- Video quá 6 phút chưa về thì gửi lệnh mới ở tài khoản khác (trước đây 10 phút). Lệnh cũ vẫn được theo dõi, video nào về trước thì dùng.

## v0.2.7 — 2026-12-28

**Video bị treo**
- Video quá 10 phút chưa về thì công cụ tự gửi lệnh mới, ưu tiên tài khoản Muse khác (trước đây chờ 45 phút). Lệnh cũ vẫn được theo dõi, video nào về trước thì dùng.
- Tài khoản mất kết nối không còn làm cảnh nằm "Đang tạo" mãi.
- Nếu cả hai lệnh đều ra video thì cảnh đó tốn giây video ở cả hai tài khoản.

## v0.2.6 — 2026-12-28

**Chạy trên trình duyệt**
- Có thêm lối tắt **Z Studio Web** ở màn hình nền và menu Start: mở Z Studio trong trình duyệt thay cho cửa sổ ứng dụng. Phim, tài khoản Muse và license dùng chung với ứng dụng.
- Giữ cửa sổ dòng lệnh đi kèm mở khi làm phim, đóng nó là tắt công cụ. Đóng thẻ trình duyệt thì phim vẫn chạy.
- Ứng dụng và bản web không chạy cùng lúc. Đang mở một bên thì đóng lại trước khi mở bên kia.
- Trên trình duyệt không tự cập nhật: mở ứng dụng Z Studio để cập nhật, hoặc tải bộ cài mới.

## v0.2.5 — 2026-12-28

**Nhiều phim cùng lúc**
- Các phim không còn xếp hàng chờ nhau: phim nào xong kịch bản thì vẽ ảnh và quay luôn, mỗi phim dùng các tài khoản Muse riêng.
- Số luồng mỗi phim tự nhập trong Cài đặt, từ 1 đến 500 (trước đây tối đa 20). Cài mới mặc định là 20, máy đã cài giữ số đang đặt.

**Khi Muse giới hạn kết nối (lỗi 429)**
- Ảnh hoặc cảnh tự chuyển sang tài khoản khác, không còn báo "Không tạo được" vì lỗi này. Phim đang kẹt vì nó sẽ tự vẽ lại.
- Nhiều tài khoản cùng bị chặn thì công cụ tạm nghỉ, báo giờ chạy tiếp, rồi tăng dần số luồng trở lại.
- Ảnh vẽ hai bước không còn phải chờ đúng tài khoản đã vẽ bước đầu.

## v0.2.4 — 2026-12-28

**Tài khoản Muse**
- Không cần bật quay nữa: công cụ tự chọn trong mọi tài khoản còn dùng được, bỏ qua tài khoản lỗi cookie hoặc hết hạn mức. Tài khoản nào không muốn dùng thì xoá khỏi danh sách.
- Thumbnail cũng tự chọn tài khoản đang rảnh, không còn phụ thuộc một tài khoản mặc định.
- Ảnh tham chiếu đang vẽ dở không còn bị kẹt khi tài khoản của nó hết hạn mức hoặc lỗi cookie.
- Góc dưới bên trái hiện số tài khoản còn dùng được. Cài đặt báo rõ khi số luồng nhiều hơn số tài khoản.

## v0.2.3 — 2026-12-28

**Số luồng**
- Số luồng trong Cài đặt giờ tính riêng cho từng phim, các phim chạy cùng lúc không phải chia nhau.
- Mỗi luồng là một tài khoản Muse, mỗi tài khoản tạo một ảnh hoặc một cảnh mỗi lúc. Muốn chạy đủ số luồng thì bật ít nhất bấy nhiêu tài khoản ở trang Tài khoản Muse.
- Ảnh tham chiếu đang vẽ dở được vẽ tiếp trước, và không còn chặn các ảnh khác.

## v0.2.2 — 2026-12-28

**Làm phim**
- Mỗi phim có thư mục lưu riêng, chọn ngay trên màn hình bắt đầu. Đổi thư mục ở phim này không ảnh hưởng phim khác.
- File chủ đề và skill đang chọn giữ riêng theo từng phim, chuyển qua lại giữa các phim không bị lẫn.

**Tài khoản Muse**
- Nhập được file JSON gộp nhiều tài khoản: một file nhập hết, giữ tên ghi trong file.

## v0.2.1 — 2026-12-28

**Tài khoản Muse**
- Tự nhận ra khi Muse báo tài khoản đã hết lượt tạo video 7 ngày: tài khoản được đánh dấu, không nhận thêm cảnh, và cảnh bị từ chối chuyển sang tài khoản khác.
- Trang Tài khoản Muse ghi rõ tài khoản nào hết lượt và ngày giờ dùng lại được. Tài khoản đó vẫn vẽ được ảnh.
- Đánh dấu tự bỏ sau 7 ngày. Muốn thử lại sớm hơn thì chọn "Đặt lại giây video".

## v0.2.0 — 2026-12-28

**Tài khoản Muse**
- Trang quản lý mới, dùng được với hàng nghìn tài khoản: nhập nhiều file cookie một lúc, lọc theo tình trạng, chọn nhiều tài khoản rồi bật quay, kiểm tra hoặc xoá cùng lúc.
- Xem hạn mức tuần và số token bổ sung còn lại của từng tài khoản.
- Đếm số giây video mỗi tài khoản đã tạo trong 7 ngày (mặc định tối đa 100 giây, sửa được) và chỉ giao cảnh cho tài khoản còn đủ giây.

**Thư mục phim**
- Mỗi kịch bản có một thư mục riêng, gồm `dau vao` (kịch bản, ảnh tham chiếu) và `dau ra` (từng cảnh, phim hoàn chỉnh, thumbnail, mô tả).
- File được chép vào ngay trong lúc làm phim. Cần chọn Thư mục lưu phim trong Cài đặt.

## v0.1.0 — 2026-12-27

Bản phát hành đầu tiên của Z Studio cho Windows.

- Làm phim bằng tài khoản Muse của bạn: tạo ảnh tham chiếu, quay từng cảnh rồi ghép thành phim
- Claude viết kịch bản từ file chủ đề, kiểm tra ảnh và xem lại phim
- Quay song song bằng nhiều tài khoản Muse, tự chuyển tài khoản khi hết hạn mức
- Làm nhiều phim theo hàng đợi, kèm tiêu đề, mô tả và thumbnail
- Kích hoạt bằng license key, tự báo khi có bản cập nhật mới

Máy cần có `ffmpeg`, `ffprobe` và Claude Code đã đăng nhập.
