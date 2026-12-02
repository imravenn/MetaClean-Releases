![MetaClean for Windows and macOS. MetaClean cho Windows và macOS.](media/metaclean-cover.webp)

**[Tiếng Việt](#tiếng-việt) · [English](#english) · [Tải bản mới nhất / Download latest release](https://github.com/imravenn/MetaClean-Releases/releases/latest)**

## Tải xuống / Download

Mở bản phát hành mới nhất và chọn bộ cài trong **Assets**.  
Open the latest release and choose your installer under **Assets**.

| Máy / Platform | Bộ cài / Installer |
| --- | --- |
| Windows x64 | `*-Windows-x64-Setup.exe` |
| Mac chip Apple / Apple Silicon | `*-macOS-arm64.pkg` |
| Mac Intel | `*-macOS-x86_64.pkg` |

Trên Mac, xem loại chip trong ** → About This Mac**.  
On Mac, check your chip in ** → About This Mac**.

## Tiếng Việt

MetaClean giúp bạn kiểm tra và gỡ metadata khỏi ảnh, video và âm thanh. Bạn có thể kéo thả nhiều file, xem kết quả quét và tạo bản sao đã làm sạch mà không mã hóa lại nội dung. File gốc được giữ lại.

- **Chỉ gỡ dấu AI** gỡ các dấu nguồn gốc được hỗ trợ, như C2PA Content Credentials hoặc IPTC `DigitalSourceType`.
- **Xoá sạch metadata** gỡ metadata không cần thiết. MetaClean giữ thông tin cần cho hiển thị, như hồ sơ màu ICC và hướng xoay, khi áp dụng được.
- Vào **Cài đặt → Chung → Kiểm tra cập nhật** để tải bản mới trong ứng dụng.

Video và âm thanh cần **FFmpeg**. Cài bằng `winget install Gyan.FFmpeg` trên Windows hoặc `brew install ffmpeg` trên macOS. MetaClean xử lý ảnh ngay sau khi cài.

## English

MetaClean inspects and removes metadata from images, video, and audio. Drag in multiple files, review the scan results, and create cleaned copies without re-encoding the content. Your originals stay intact.

- **Remove AI markers only** removes supported provenance markers such as C2PA Content Credentials or IPTC `DigitalSourceType`.
- **Strip metadata** removes nonessential metadata while keeping information needed for display, such as ICC color profiles and orientation, where applicable.
- Go to **Settings → General → Check for updates** to download a newer version from the app.

Video and audio require **FFmpeg**. Install it with `winget install Gyan.FFmpeg` on Windows or `brew install ffmpeg` on macOS. Images work immediately after installing MetaClean.

## Định dạng hỗ trợ / Supported formats

| Loại file / Media | Định dạng / Formats |
| --- | --- |
| Ảnh / Images | JPG, JPEG, PNG, WebP |
| Video | MP4, MOV, M4V |
| Âm thanh / Audio | MP3, WAV, M4A |

## Giao diện / Screenshots

![Làm sạch file mẫu / Cleaning sample files in MetaClean.](media/metaclean-clean.webp)

<details>
<summary>Xem Dashboard / View Dashboard</summary>

![Thống kê trên dữ liệu mẫu / Dashboard with sample processing statistics.](media/metaclean-dashboard.webp)

</details>

[Lịch sử phiên bản / Release history](https://github.com/imravenn/MetaClean-Releases/releases)
