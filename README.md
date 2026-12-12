# Dùng thử ngay trên máy

1. Giải nén rồi nhấp đúp vào index.html để mở bằng Safari, Chrome hoặc Firefox. Không cần cài đặt hay đăng nhập. Trang mở với bốn chủ đề trống.
2. Chọn **Thêm bài viết** hoặc **Thêm chủ đề**. Chọn **Xem thử** để ẩn các nút soạn bài, rồi **Chỉnh sửa** để quay lại.
3. **Lưu bản nháp** chỉ cập nhật thẻ trình duyệt. Trước khi đóng hoặc tải lại, nhấn **Tải bai-viet.txt** và kiểm tra tệp vừa tải. Trình duyệt có thể thêm số vào tên tệp nếu có bản cũ.
4. Lần sau, mở index.html rồi chọn **Mở tệp .txt** và chọn bản mới nhất. Bạn cũng có thể sửa tệp bằng trình soạn thảo văn bản thuần túy (UTF-8) và mở lại trong trang. Vì lý do bảo mật, trình duyệt không tự đọc hay ghi đè tệp bên cạnh index.html.
5. Không có gì được đăng tự động. Khi sẵn sàng, dùng bản đã lưu mới nhất với tên chính xác **bai-viet.txt** thay cho tệp mẫu trước khi đưa lên GitHub. Giữ nguyên index.html.

---

# Sổ bài viết trên GitHub Pages

Trang này giữ bốn chủ đề ban đầu. Bạn chỉ cần sửa **bai-viet.txt** để quản lý nội dung. Bản này hoạt động độc lập với trang riêng trên ChatGPT. Dữ liệu giữa hai trang không tự đồng bộ.

## Đưa trang lên GitHub

1. Giải nén tệp ZIP trên máy. Đăng nhập GitHub và vào https://github.com/new.
2. Đặt tên kho là `so-bai-viet`. Chọn **Public** nếu muốn công khai và dùng GitHub Free. Chọn **Create repository**. Mọi người có thể đọc cả nội dung lẫn lịch sử thay đổi trong kho công khai. Chỉ đưa lên những gì bạn sẵn sàng chia sẻ.
3. Chọn **uploading an existing file** (hoặc **Add file → Upload files**). Kéo ba tệp `index.html`, `bai-viet.txt` và `README.md` vào trang. Chọn **Commit changes**. Cả ba tệp phải nằm ngay ở thư mục gốc, không nằm trong thư mục con.
4. Vào **Settings → Pages → Build and deployment**. Chọn **Deploy from a branch** rồi chọn **main** và **/(root)**. Nhấn **Save**. Nếu nhánh chính có tên khác, chọn nhánh chứa ba tệp.
5. Sau khi GitHub triển khai xong, mở **Settings → Pages → Visit site**. Địa chỉ thường là `https://TEN-TAI-KHOAN.github.io/so-bai-viet/`. Thay TEN-TAI-KHOAN bằng tên đăng nhập của bạn.

## Cách 1 · Sửa trực tiếp trên GitHub

Trong kho, mở **bai-viet.txt**, bấm biểu tượng bút chì. Mỗi chủ đề nằm trong ngoặc vuông trên một dòng riêng. Mỗi bài nằm trên một dòng bên dưới chủ đề, với dấu | ngăn cách tiêu đề và đường dẫn. Ví dụ minh họa:

```text
[Lịch sử]
Một chuyện xưa | https://example.org/bai-1
Chuyện phố cổ | https://example.org/bai-2

[Toán học]
Một bài toán nhỏ | https://example.org/bai-3
```

Thay các liên kết ví dụ bằng liên kết thật lấy từ mục **Sao chép liên kết** của từng bài trên mạng xã hội. Dùng địa chỉ bắt đầu bằng https:// hoặc http://. Nếu liên kết chứa dấu |, thay dấu đó bằng %7C.

- Thêm bài mới ngay dưới tên chủ đề để bài hiện đầu danh sách.
- Di chuyển cả dòng để đổi thứ tự hoặc đổi chủ đề. Xóa dòng để gỡ liên kết khỏi sổ.
- Đổi tên trong ngoặc vuông hoặc thêm một dòng như `[Văn học]` để tạo chủ đề. Giữ lại ít nhất một chủ đề.
- Bấm **Commit changes** và xác nhận trên nhánh đang xuất bản. Đợi GitHub cập nhật rồi tải lại trang.

## Cách 2 · Dùng biểu mẫu tiếng Việt

1. Mở trang đã triển khai và thêm `?edit` ngay sau dấu / cuối địa chỉ, ví dụ `https://TEN-TAI-KHOAN.github.io/so-bai-viet/?edit`. Có thể đánh dấu trang này trong trình duyệt.
2. Chọn **Thêm bài viết**, nhập tiêu đề, dán liên kết, chọn chủ đề và bấm **Lưu bản nháp**. Để sửa một bài, mở chủ đề rồi bấm bút chì. Có thể thêm chủ đề hoặc đổi tên. Chỉ xóa được chủ đề trống khi còn ít nhất một chủ đề khác.
3. Chọn **Sao chép nội dung**. Mở kho trên GitHub ở thẻ khác, mở **bai-viet.txt**, bấm bút chì, chọn toàn bộ nội dung cũ và dán bản mới. Kiểm tra lại trước khi bấm **Commit changes**. Trên máy Mac, dùng ⌘A rồi ⌘V trong ô soạn thảo.
4. Nếu trình duyệt không cho sao chép, chọn **Tải bai-viet.txt** rồi mở tệp vừa tải và sao chép nội dung. Có thể lưu tệp này làm bản dự phòng.

Bản nháp chỉ tồn tại trong thẻ đang mở. Hãy sao chép hoặc tải tệp trước khi đóng hoặc làm mới trang. Mọi người đều có thể thử biểu mẫu, nhưng chỉ người có quyền ghi vào kho mới có thể trực tiếp cập nhật trang đã xuất bản. Không đưa mật khẩu hoặc mã truy cập GitHub vào tệp.

## Lưu ý

- Trên GitHub Pages, trang tự đọc bai-viet.txt qua HTTP. Để thử trên máy có Python 3, chạy `python3 -m http.server 8000 --bind 127.0.0.1` trong thư mục đã giải nén và mở http://127.0.0.1:8000/.
- Nếu thấy lỗi, kiểm tra số dòng được báo và tên tệp bai-viet.txt. Nếu trang chưa cập nhật, xem mục **Actions** trong kho.
- Trang chỉ lưu tiêu đề và liên kết. Quyền đọc bài gốc vẫn do mạng xã hội quyết định.
