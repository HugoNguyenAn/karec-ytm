# Changelog — karec ytm (YTM-RS Multi-Rec)

## v2.2.1 — 2026-12-26
- Persistent slot cards with `INotifyPropertyChanged` and frozen brushes (eliminates 500ms rebuilds and dropped clicks).
- Native Explorer reveal via `SHOpenFolderAndSelectItems` (`STA` + `AllowSetForegroundWindow`) for reliable handling of Unicode file names, spaces, and parentheses.
- Async background execution for opening video, revealing folders, window activation, and VRAM cleanup; debounced atomic config saving.
- Removed the redundant manual `L` button (Lyrics auto-prepare handles it on record).
- Added `SessionStateChanged` events for instant state transitions and parallel `Record All`.
- Refined record button hover styling, responsive header layout, and diffed `FpsDiagDialog` log updates.

## v2.2.0 — 2026-12-26
- Added `YtmUiInspector` for smart non-destructive Lyrics auto-prepare and zero-focus Play/Pause control.

## v2.1.0 — 2026-12-26
- Fixed DirectML vocal 0% handling, UTF-8 (no BOM) config serialization, and single-language lyrics option.

## v2.0.0 — 2026-12-26
- Rewritten in **C# / WPF (.NET 10)** with Windows 11 Fluent styling, Per-Monitor V2 DPI scaling, zero-copy **WGC + D3D11 + NVENC** capture, per-PID **WASAPI** audio, and live GPU/VRAM monitoring.

## v1.8.0 – v1.8.3 — 2026-12-22 → 2026-12-24
- Initial Rust prototype (superseded by the .NET 10 architecture in `v2.0.0`).
