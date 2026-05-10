# Ứng dụng desktop TaiVideo

Ứng dụng giao diện PySide6 dùng `yt-dlp` để tải video hoặc âm thanh với giao diện tiếng Việt dễ dùng trên Windows.

## Tính năng
- Dán liên kết và tải `video` hoặc `âm thanh mp3`
- Chọn chế độ `Tương thích tốt với Windows` hoặc `Chất lượng cao nhất`
- Có thể lấy cookie từ Edge, Chrome hoặc Firefox khi YouTube yêu cầu xác minh đăng nhập
- Có thể nạp thủ công file `cookies.txt` khi Chrome/Edge trên Windows không cho đọc cookie trực tiếp
- Có mục `Hướng dẫn lấy Cookie` trên thanh menu để xem nhanh hướng dẫn lấy `cookies.txt`
- Chọn thư mục lưu
- Cập nhật `yt-dlp` ngay trong app
- Tự tải và cài `yt-dlp`, `ffmpeg`, `ffprobe`, `deno` khi máy mới chưa có
- Mở thư mục tải về sau khi xong
- Đóng gói thành bản một file `.exe` để dễ mang sang máy khác
- Có thể đóng gói thành bộ cài Windows để cài vào `C:\Program Files\TaiVideo` và tạo shortcut Desktop

## Chạy từ mã nguồn
```powershell
c:/python314/python.exe .\desktop_app\taivideo_app.py
```

## Build bản mang sang máy khác
```powershell
powershell -ExecutionPolicy Bypass -File .\desktop_app\build_release.ps1
```

Bản build sẽ nằm trong `dist_desktop_app/TaiVideoApp/`.

## Build bộ cài Windows
- Cài `Inno Setup 6` trước.
- Sau đó chạy:

```powershell
powershell -ExecutionPolicy Bypass -File .\desktop_app\build_installer.ps1
```

- File cài đặt sẽ nằm trong `dist_installer/TaiVideo-Setup.exe`.
- Bộ cài sẽ cài app vào `C:\Program Files\TaiVideo`, tạo shortcut ngoài Desktop và tự chạy bước chuẩn bị công cụ lần đầu.

## Ghi chú về chất lượng
- `Tương thích tốt với Windows`: ưu tiên `mp4 + m4a` để dễ phát trên Windows Media Player.
- `Chất lượng cao nhất`: ưu tiên chất lượng tối đa, có thể dùng container `mkv` khi cần để tránh xung đột giữa codec và định dạng tệp.

## Mang sang máy khác
- Copy thư mục `dist_desktop_app/TaiVideoApp/` hoặc chỉ cần mang file `TaiVideoApp.exe` và `README_APP.md` sang máy Windows khác.
- Khi mở lần đầu, ứng dụng sẽ tự tạo thư mục dữ liệu trong `%LOCALAPPDATA%\TaiVideo` và tải các công cụ cần thiết.
- Nếu app báo thiếu công cụ, bấm `Cài công cụ` hoặc đồng ý khi app hỏi tự cài.
- Máy đích không cần cài Python.
- Máy đích cần có Internet ở lần chạy đầu để app tải công cụ.

## Khi cài bằng bộ cài Windows
- File chương trình nằm trong `C:\Program Files\TaiVideo\TaiVideoApp.exe`.
- Dữ liệu cấu hình và bộ công cụ được lưu trong `%LOCALAPPDATA%\TaiVideo`.
- Thư mục tải mặc định là `Downloads\TaiVideo` của người dùng đang đăng nhập.
- Ngay sau khi cài xong, bộ cài tự mở app ở chế độ chuẩn bị môi trường để tải các công cụ cần thiết; sau đó người dùng chỉ cần bấm shortcut Desktop là dùng luôn.
- Vì dữ liệu không nằm trong `Program Files`, app cập nhật công cụ và tải video ổn định hơn.
