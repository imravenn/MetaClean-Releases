![MetaClean. Gỡ metadata khỏi ảnh, video và âm thanh.](media/metaclean-cover.webp)

MetaClean giúp bạn kiểm tra và gỡ metadata khỏi file trước khi chia sẻ. Ứng dụng xử lý hàng loạt, giữ file gốc và xuất bản sao đã làm sạch mà không mã hóa lại nội dung.

## Tải MetaClean

**[Mở bản phát hành mới nhất](https://github.com/imravenn/MetaClean-Releases/releases/latest)** và chọn bộ cài trong mục **Assets**.

| Máy của bạn | Bộ cài |
| --- | --- |
| Windows 64-bit | File kết thúc bằng `Windows-x64-Setup.exe` |
| Mac chip Apple M-series | File kết thúc bằng `macOS-arm64.pkg` |
| Mac Intel | File kết thúc bằng `macOS-x86_64.pkg` |

Trên macOS, mở ** → About This Mac** để xem máy dùng chip Apple hay Intel.

## Giao diện

![Giao diện Làm sạch của MetaClean với danh sách file mẫu và chi tiết metadata.](media/metaclean-clean.webp)

Kéo thả ảnh, video hoặc thư mục vào **Làm sạch**. Chọn một file để xem metadata phát hiện được, rồi chọn chế độ xử lý.

| Chế độ | Dùng khi |
| --- | --- |
| **Chỉ gỡ dấu AI** | Bạn muốn gỡ các dấu nguồn gốc được hỗ trợ, như C2PA Content Credentials hoặc IPTC `DigitalSourceType`, và giữ các metadata khác theo định dạng. |
| **Xóa sạch metadata** | Bạn muốn gỡ metadata không cần thiết. MetaClean giữ thông tin cần cho hiển thị, như hồ sơ màu ICC và hướng xoay khi áp dụng được. |

<details>
<summary>Xem Dashboard với dữ liệu mẫu</summary>

![Dashboard MetaClean hiển thị số file đã xử lý và thống kê metadata.](media/metaclean-dashboard.webp)

</details>

## Định dạng hỗ trợ

| Loại file | Định dạng |
| --- | --- |
| Ảnh | JPG, JPEG, PNG, WebP |
| Video | MP4, MOV, M4V |
| Âm thanh | MP3, WAV, M4A |

Video và âm thanh cần **FFmpeg**. Nếu máy chưa có, cài bằng `winget install Gyan.FFmpeg` trên Windows hoặc `brew install ffmpeg` trên macOS. Các file ảnh có thể xử lý ngay sau khi cài MetaClean.

## Cập nhật ứng dụng

MetaClean kiểm tra bản mới khi mở. Bạn cũng có thể vào **Cài đặt → Chung → Kiểm tra cập nhật**, rồi bấm **Tải và cài đặt** khi có phiên bản mới.

[Lịch sử phiên bản](https://github.com/imravenn/MetaClean-Releases/releases)
