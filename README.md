# Hướng dẫn sử dụng TaiVideo

TaiVideo là ứng dụng tải video hoặc âm thanh từ YouTube và nhiều trang hỗ trợ bởi `yt-dlp`, có giao diện tiếng Việt, dễ dùng trên Windows.

File cài đặt nằm cùng thư mục này:
- `TaiVideo-Setup.exe`

---

## 1. Cài đặt phần mềm

### Cách cài
1. Mở file `TaiVideo-Setup.exe`
2. Chọn `Next` cho tới khi cài xong
3. Sau khi cài xong:
   - Phần mềm sẽ được cài vào `C:\Program Files\TaiVideo`
   - Desktop sẽ có icon `TaiVideo`
   - Ứng dụng sẽ tự chuẩn bị công cụ cần thiết lần đầu

### Lần chạy đầu tiên
- Khi mới cài, ứng dụng sẽ tự tải các công cụ nền cần thiết như:
  - `yt-dlp`
  - `ffmpeg`
  - `ffprobe`
  - `deno`
- Máy cần có Internet ở lần đầu này
- Sau khi chuẩn bị xong, những lần sau chỉ cần mở icon Desktop là dùng luôn

---

## 2. Giao diện chính gồm những gì

Khi mở ứng dụng, bạn sẽ thấy các phần sau:

### `Liên kết`
- Dán link video hoặc link playlist vào đây
- Ví dụ: link YouTube, TikTok, Facebook video, v.v.

### `Thư mục lưu`
- Nơi file tải về sẽ được lưu
- Có thể gõ đường dẫn trực tiếp hoặc bấm `Chọn thư mục`

### `Chế độ`
- `Video`: tải video
- `Âm thanh MP3`: chỉ lấy âm thanh và chuyển sang MP3

### `Ưu tiên chất lượng`
- `Tương thích tốt với Windows`: ưu tiên tải kiểu dễ mở nhất trên máy Windows
- `Chất lượng cao nhất`: ưu tiên chất lượng tối đa, đôi khi file lớn hơn hoặc định dạng khác hơn

### `Cookie đăng nhập`
- Dùng khi YouTube yêu cầu xác minh đăng nhập hoặc báo chống bot
- Có thể chọn lấy cookie từ:
  - Microsoft Edge
  - Google Chrome
  - Firefox

### `File cookies.txt`
- Dùng file cookie xuất thủ công
- Thường là cách ổn định nhất nếu trình duyệt không cho app đọc cookie trực tiếp

### Các ô chọn
- `Cho phép tải playlist`: bật nếu muốn tải cả playlist
- `Cập nhật yt-dlp trước khi tải`: nên bật khi YouTube đổi cách chặn
- `Mở thư mục sau khi tải xong`: tiện để mở thư mục ngay sau khi tải

### Các nút chính
- `Tải ngay`: bắt đầu tải
- `Dừng`: dừng tiến trình đang chạy
- `Cập nhật yt-dlp`: cập nhật công cụ tải
- `Cài công cụ`: cài lại công cụ nếu cần
- `Mở thư mục tải`: mở nơi lưu file
- `Kiểm tra công cụ`: xem app đã có đủ công cụ chưa

---

## 3. Cách tải video

### Tải video bình thường
1. Dán link vào ô `Liên kết`
2. Chọn `Thư mục lưu`
3. Chọn `Chế độ = Video`
4. Chọn `Ưu tiên chất lượng`
5. Bấm `Tải ngay`

### Tải âm thanh MP3
1. Dán link vào ô `Liên kết`
2. Chọn thư mục lưu
3. Đổi `Chế độ` sang `Âm thanh MP3`
4. Bấm `Tải ngay`

---

## 4. Khi nào cần dùng cookie

Bạn chỉ cần cookie khi gặp các tình huống như:
- YouTube báo cần đăng nhập
- YouTube báo xác minh bạn không phải bot
- Video riêng tư hoặc giới hạn theo tài khoản
- App báo không lấy được dữ liệu từ YouTube dù link đúng

Nếu tải bình thường được thì **không cần dùng cookie**.

---

## 5. Cách lấy `cookies.txt` dễ hiểu nhất

Đây là cách ổn định nhất nếu Chrome hoặc Edge bị lỗi khi app đọc cookie trực tiếp.

### Cách 1: Lấy `cookies.txt` từ Chrome hoặc Edge
1. Mở Chrome hoặc Edge
2. Đăng nhập đúng tài khoản YouTube bạn đang dùng
3. Cài tiện ích:
   - `Get cookies.txt LOCALLY`
4. Mở trang YouTube khi đang đăng nhập
5. Bấm vào tiện ích đó
6. Xuất file `cookies.txt`
7. Lưu file ở nơi dễ nhớ, ví dụ `Downloads`
8. Quay lại TaiVideo
9. Ở mục `File cookies.txt`, bấm `Chọn file cookie`
10. Chọn đúng file vừa xuất
11. Bấm `Tải ngay`

### Cách 2: Dùng Firefox
Firefox thường ổn định hơn Chrome/Edge trên Windows khi làm việc với cookie.

1. Cài và mở Firefox
2. Đăng nhập YouTube trong Firefox
3. Cài tiện ích xuất `cookies.txt`
4. Xuất file `cookies.txt`
5. Chọn file đó trong TaiVideo
6. Tải lại video

### Lưu ý rất quan trọng về cookie
- `cookies.txt` giống như phiên đăng nhập của bạn
- Không gửi file này cho người khác
- Không đăng công khai lên mạng
- Nếu nghi bị lộ, hãy đăng xuất tài khoản rồi đăng nhập lại để làm mới phiên

---

## 6. Dùng mục `Cookie đăng nhập` hay `File cookies.txt`?

### Nên dùng `Cookie đăng nhập` khi:
- Bạn muốn thử nhanh
- Trình duyệt đang đăng nhập sẵn
- App đọc được cookie trực tiếp

### Nên dùng `File cookies.txt` khi:
- Chrome/Edge báo lỗi đọc cookie
- Đã thử `Cookie đăng nhập` nhưng không tải được
- Muốn cách ổn định hơn

Khuyến nghị thực tế:
1. Thử tải không cần cookie trước
2. Nếu lỗi, thử `Cookie đăng nhập`
3. Nếu vẫn lỗi, dùng `File cookies.txt`

---

## 7. Tên file tải về

Phần mềm hiện được cấu hình để:
- Cố gắng giữ tên gần với tiêu đề thật của video
- Không thêm mã `[id]` vào cuối tên như trước
- Hạn chế làm xấu tên file không cần thiết

Lưu ý:
- Các file đã tải từ bản cũ sẽ không tự đổi tên
- Chỉ các file tải từ bản mới mới dùng cách đặt tên mới

---

## 8. Công cụ nền được cài vào đâu

### File chương trình chính
- `C:\Program Files\TaiVideo`

### Công cụ nền và dữ liệu ứng dụng
- `%LOCALAPPDATA%\TaiVideo`

Thường sẽ là:
- `C:\Users\TênUser\AppData\Local\TaiVideo`

Bên trong đó có thể có:
- `portable\bin\yt-dlp.exe`
- `portable\bin\ffmpeg.exe`
- `portable\bin\ffprobe.exe`
- `portable\bin\deno.exe`

### Vì sao không để công cụ trong `Program Files`
- Vì `Program Files` thường cần quyền admin để sửa
- Để ở thư mục người dùng thì app tự cập nhật dễ hơn
- Giảm lỗi quyền ghi khi cập nhật `yt-dlp`

---

## 9. Các lỗi thường gặp và cách xử lý

### Lỗi 1: App báo thiếu công cụ
Cách xử lý:
1. Bấm `Cài công cụ`
2. Nếu vẫn lỗi, kiểm tra mạng Internet
3. Tắt phần mềm diệt virus nếu nó chặn nhầm
4. Mở lại app và thử lại

### Lỗi 2: YouTube báo cần đăng nhập hoặc chống bot
Cách xử lý:
1. Thử lại không dùng cookie
2. Nếu không được, chọn `Cookie đăng nhập`
3. Nếu vẫn lỗi, dùng `File cookies.txt`
4. Nếu Chrome/Edge không ổn, thử Firefox

### Lỗi 3: Tải xong nhưng video không có tiếng
Phần mềm hiện đã ưu tiên kiểu tải tương thích hơn với Windows.
Nếu vẫn gặp:
1. Thử tải lại bằng bản mới
2. Chọn `Tương thích tốt với Windows`
3. Mở bằng VLC nếu Windows Media Player phát không đủ codec

### Lỗi 4: Không tải được dù link đúng
Thử theo thứ tự:
1. Bấm `Cập nhật yt-dlp`
2. Thử lại link
3. Dùng cookie
4. Đổi trình duyệt cookie sang Firefox

### Lỗi 5: Không build hay không chạy được sau khi cài
- Gỡ bản cũ
- Cài lại bằng file `TaiVideo-Setup.exe` mới nhất
- Mở app bằng icon Desktop mới tạo lại

---

## 10. Quy trình dùng khuyến nghị

Nếu bạn muốn dùng ổn định nhất, hãy làm theo thứ tự này:

### Tải video thường
1. Mở TaiVideo
2. Dán link
3. Chọn thư mục lưu
4. Để `Chế độ = Video`
5. Để `Ưu tiên chất lượng = Tương thích tốt với Windows`
6. Bấm `Tải ngay`

### Nếu bị YouTube chặn
1. Chọn `Cookie đăng nhập`
2. Nếu không được, xuất `cookies.txt`
3. Nạp file đó ở `File cookies.txt`
4. Bấm tải lại

### Nếu app có vẻ lỗi sau một thời gian
1. Bấm `Cập nhật yt-dlp`
2. Nếu vẫn chưa ổn, bấm `Cài công cụ`
3. Nếu vẫn lỗi, gỡ và cài lại bản mới nhất

---

## 11. Mẹo để dùng ổn định hơn

- Nên để `Tương thích tốt với Windows` nếu bạn chỉ cần file dễ mở
- Chỉ bật `playlist` khi thật sự muốn tải cả danh sách
- Chỉ dùng cookie khi cần
- Nếu tải YouTube hay bị lỗi, hãy cập nhật `yt-dlp` trước
- Nếu Chrome/Edge không cho đọc cookie, hãy dùng `cookies.txt`
- Nếu muốn xem file vừa tải, bật `Mở thư mục sau khi tải xong`

---

## 12. Tóm tắt ngắn cho người mới

### Muốn tải video
- Dán link → chọn thư mục → bấm `Tải ngay`

### Muốn tải MP3
- Dán link → đổi sang `Âm thanh MP3` → bấm `Tải ngay`

### Nếu YouTube chặn
- Thử `Cookie đăng nhập`
- Không được nữa thì dùng `File cookies.txt`

### Nếu app báo thiếu công cụ
- Bấm `Cài công cụ`

---

## 13. File quan trọng trong thư mục này

- `TaiVideo-Setup.exe`: file cài đặt phần mềm
- `README.md`: hướng dẫn sử dụng này

---

Chúc bạn dùng TaiVideo thuận tiện và ổn định.
