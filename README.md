# karec ytm — YTM-RS Multi-Rec

**Multi-instance 1080p 60fps window recorder (WGC + D3D11 + NVENC) for `ytm-rs` on Windows 10 / 11.**

[![Release](https://img.shields.io/github/v/release/HugoNguyenAn/karec-ytm?style=flat-square&color=0078D4)](https://github.com/HugoNguyenAn/karec-ytm/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078D4?style=flat-square)](#yêu-cầu-hệ-thống)
[![.NET](https://img.shields.io/badge/.NET-10%20WPF-512BD4?style=flat-square)](#yêu-cầu-hệ-thống)
[![License](https://img.shields.io/badge/License-Freeware%20(Non--Commercial)-2ea44f?style=flat-square)](LICENSE.txt)

[🇬🇧 English](README.en.md) · [⬇️ Tải v2.2.1](https://github.com/HugoNguyenAn/karec-ytm/releases/latest) · [📝 Changelog](CHANGELOG.md) · [🔐 SHA-256](SHA256SUMS.txt)

---

## Tổng quan

**karec ytm** (`YTM-RS Multi-Rec v2.2.1`) là ứng dụng desktop Windows viết bằng **C# / WPF (.NET 10)** giúp mở, quản lý và quay đồng thời nhiều cửa sổ `ytm-rs` với hiệu năng cao. Ứng dụng sử dụng pipeline ghi hình phần cứng **WGC + Direct3D 11 + MediaFoundation NVENC**, tách âm thanh riêng theo từng tiến trình bằng **WASAPI per-PID**, và chạy hoàn toàn cục bộ.

## Kiến trúc & Tính năng

- **Ghi hình phần cứng Zero-Copy:** Windows Graphics Capture (WGC) → D3D11 → NVENC (`1080p 16:9`, `1080p Dọc 9:16`, `Native`; `30 / 60 / 90 FPS`; tùy chỉnh `CQ`).
- **Âm thanh tách riêng từng cửa sổ:** Bắt âm thanh theo **PID qua WASAPI**, hỗ trợ định tuyến **VB-Cable** riêng cho từng slot.
- **Tự chuẩn bị trước khi quay:** Tự động bật Lyrics, tua về `0:00`, căn khung `16:9`, hỗ trợ tùy chọn tắt lời hát (Vocal 0%) và chế độ một ngôn ngữ.
- **Điều khiển song song:** `Quay TẤT CẢ (Ctrl+Enter)`, `Dừng TẤT CẢ`, `Tối ưu tất cả`, `+ Thêm slot`, mở bài theo link/Video ID kèm icon taskbar riêng cho từng slot.
- **Quay ngầm & tự dừng:** Giữ ổn định FPS khi thu nhỏ cửa sổ; hỗ trợ tự dừng khi hết bài hoặc theo bộ đếm giây.
- **Giao diện mượt & chuẩn DPI:**
  - Thẻ slot cập nhật tại chỗ qua `INotifyPropertyChanged` (không rebuild danh sách theo timer, phản hồi tức thì).
  - Mở video và mở Explorer bằng API gốc `SHOpenFolderAndSelectItems` (`STA` + `AllowSetForegroundWindow`), xử lý tốt tên file có dấu tiếng Việt, khoảng trắng và ký tự đặc biệt.
  - Hỗ trợ **Per-Monitor V2 DPI**, zoom nhanh (`Ctrl + +` / `Ctrl + -`), bảng theo dõi **GPU / VRAM / encoder** và chẩn đoán FPS.

## Yêu cầu hệ thống

| Thành phần | Yêu cầu |
|---|---|
| Hệ điều hành | Windows 10 (19041+) hoặc Windows 11 (x64) |
| Runtime | [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) |
| GPU | Hỗ trợ Direct3D 11 & hardware encoder (khuyến nghị NVIDIA NVENC) |
| Tùy chọn | VB-Cable (nếu muốn định tuyến âm thanh riêng từng slot), `ytm-rs` |

## Cài đặt & sử dụng

1. Tải **`karec-ytm-v2.2.1-win-x64.zip`** từ [Releases](https://github.com/HugoNguyenAn/karec-ytm/releases/latest).
2. *(Tùy chọn)* Kiểm tra mã băm bằng `SHA256SUMS.txt`.
3. Giải nén toàn bộ thư mục và chạy **`Launch_karec_ytm.bat`** hoặc **`YtmMultiRec.exe`**.

## License

Miễn phí cho mục đích cá nhân, học tập và phi thương mại. Xem [`LICENSE.txt`](LICENSE.txt).
