# karec ytm — YTM-RS Multi-Rec

**Multi-instance 1080p 60fps window recorder (WGC + D3D11 + NVENC) for `ytm-rs` on Windows 10 / 11.**

[![Release](https://img.shields.io/github/v/release/HugoNguyenAn/karec-ytm?style=flat-square&color=0078D4)](https://github.com/HugoNguyenAn/karec-ytm/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078D4?style=flat-square)](#system-requirements)
[![.NET](https://img.shields.io/badge/.NET-10%20WPF-512BD4?style=flat-square)](#system-requirements)
[![License](https://img.shields.io/badge/License-Freeware%20(Non--Commercial)-2ea44f?style=flat-square)](LICENSE.txt)

[🇻🇳 Tiếng Việt](README.md) · [⬇️ Download v2.2.1](https://github.com/HugoNguyenAn/karec-ytm/releases/latest) · [📝 Changelog](CHANGELOG.md) · [🔐 SHA-256](SHA256SUMS.txt)

---

## Overview

**karec ytm** (`YTM-RS Multi-Rec v2.2.1`) is a Windows desktop utility built with **C# / WPF (.NET 10)** to launch, manage, and simultaneously record multiple `ytm-rs` windows. It uses a hardware-accelerated **WGC + Direct3D 11 + MediaFoundation NVENC** pipeline with **per-PID WASAPI** audio isolation and runs completely locally.

## Key Features

- **Zero-Copy Hardware Capture:** WGC → D3D11 → NVENC (`1080p 16:9`, `1080p Vertical 9:16`, or `Native`; `30 / 60 / 90 FPS`; tunable `CQ`).
- **Per-PID Audio Isolation:** Captures audio per process via **WASAPI**, with optional **VB-Cable** routing per slot.
- **Smart Auto-Prepare:** Automatically enables Lyrics, seeks to `0:00`, fits `16:9`, with optional Vocal 0% and single-language modes.
- **Parallel Batch Control:** `Record All (Ctrl+Enter)`, `Stop All`, `Optimize All`, `+ Add Slot`, and open by URL / Video ID with per-slot taskbar icons.
- **Minimize-Safe & Auto-Stop:** Maintains FPS when minimized; supports end-of-track or timer-based auto-stop.
- **Responsive Fluent UI:**
  - In-place slot updates via `INotifyPropertyChanged` (zero rebuild flicker or dropped clicks).
  - Native Explorer reveal via `SHOpenFolderAndSelectItems` (`STA` + `AllowSetForegroundWindow`) for reliable Unicode filename support.
  - **Per-Monitor V2 DPI**, quick zoom (`Ctrl + +` / `Ctrl + -`), live **GPU / VRAM / encoder** panel, and FPS diagnostics.

## System Requirements

- Windows 10 (19041+) or Windows 11 (x64)
- [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
- Direct3D 11 GPU with hardware encoder (NVIDIA NVENC recommended)
- Optional: VB-Cable for isolated audio routing, `ytm-rs`

## Quick Start

1. Download **`karec-ytm-v2.2.1-win-x64.zip`** from [Releases](https://github.com/HugoNguyenAn/karec-ytm/releases/latest).
2. *(Optional)* Verify checksum with `SHA256SUMS.txt`.
3. Extract the archive and run **`Launch_karec_ytm.bat`** or **`YtmMultiRec.exe`**.

## License

Free for personal, educational, and non-commercial use. See [`LICENSE.txt`](LICENSE.txt).
