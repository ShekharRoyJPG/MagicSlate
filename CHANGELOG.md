# MagicSlate Changelog

## v0.2.0 — Studio Workflow, AI Layer Splitter & Interactive Editors

### What's New
- **Offline AI Layer Splitter (`Split into Layers`)**: Decompose flat photos into editable Text (Windows OCR), Foreground/Subject cutouts (bundled **IS-Net** `layer_split.onnx` + **U2NetP**), and cleanly inpainted backgrounds (**LaMa**), plus interactive **Click-to-Extract** for picking missed objects.
- **Upgraded Offline AI Drawer & Creative Tools**: Added **AI Image Expand**, **Writing Assistant** (rewrite, shorten, tone shift, translate), **Captions / Text-to-Speech**, and a cleaner task-oriented AI Studio drawer.
- **Home Hub & Bottom Page Strip**: Added a Canva-style Home view with quick format cards (`px`/`mm`/`cm`/`in` custom sizes), recents, favorites, folders, trash, and an upgraded bottom page bar with Pages Grid Overview.
- **Interactive Charts & Tables**:
  - Charts now support live CSV series/category editing, Legend / Labels / Grid toggles, Number Format presets (`Raw`, `$`, `%`, `K`), and series color pickers.
  - Tables add an interactive cell grid editor right in the Inspector, CSV bulk paste, `.xlsx` import, Header/Cell/Text color swatches, Font Size & Cell Padding sliders, and Banded Rows.
- **Elements, Draw & Vector Pen Studio**:
  - Fixed sidebar clipping and replaced cramped 4-column buttons with readable 3-column icon tiles and wrapping filter chips.
  - Added a Live Stroke Preview canvas, quick brush Size (`2px–40px`) and Flow (`25%–100%`) presets, Smooth Bezier Curve toggle, Vector Pen Stroke/Fill customization, and `Undo Node`.
- **Custom Brand Kits & Bulk Studio**: Create, rename, delete, and customize Brand Kit palettes and Heading/Body fonts; use one-click CSV sample presets and clickable `{{column}}` placeholder tags for multi-page Bulk Create.
- **Workflow & Audio Upgrades**: Non-destructive image crop, `.plm` SQLite **Version Snapshots**, live WASAPI **Voice Recorder** into audio tracks, saved Export Presets, and customizable shortcuts/preferences.

### Installing & Updating
- **New Install / Upgrade from `v0.1.0`:** Run **`MagicSlate-Setup-v0.2.0-win64.exe`** (includes all runtime DLLs plus the new `layer_split.onnx` IS-Net AI model).
- **Quick Update (when runtime DLLs & models haven't changed):** Replace `MagicSlate.exe` (`51.72 MB`) inside your existing MagicSlate install folder (`%LOCALAPPDATA%\Programs\MagicSlate\`).

---

## v0.1.0 — Initial Windows x64 Release

### Highlights
- **MagicSlate Studio UI**: Rebranded app identity with native Windows icon, Light/Dark/High-Contrast themes, Command Palette (`Ctrl+K`), Pages Grid View, Explorer Drag & Drop, and responsive Inspector layout.
- **Full Design & Typography Engine**: Multi-page D3D12 + Skia canvas, complex-script shaping (English, Arabic RTL, Bengali), curved text, 10 text effects, offline spellcheck, Text-to-Paths, SVG vector import, gradients, blend modes, vector booleans, and 5 brush variants.
- **Photo, Data & Brand Kits**: GIF import, `.cube` 3D LUTs, device mockups, photo palette extraction, 9 chart types, `.xlsx` table import, QR code generator, Brand Kits, and CSV bulk page creation.
- **Video, Audio & Presenter View**: Multi-track timeline with ripple delete, reverse, speed, beat detection, audio EQ/noise reduction/ducking, `.srt` subtitles, `Matched Move` transitions, and Presenter View with Laser Pointer & live Ink Drawing.
- **Offline Exports & Preflight**: PNG, JPG, WebP, SVG, RGB/CMYK ICC PDF (with bleed & crop marks), editable `.pptx`, MP4/WebM/GIF video, and Print/WCAG Accessibility Audit.
- **Bundled Offline AI Packs**: U2NetP background remover, Real-ESRGAN 2x upscaler, LaMa object eraser, SDXS-512 text-to-image diffusion, and Qwen2.5-0.5B GGUF layout assistant running in an isolated `--ai-worker` process with DirectML GPU + CPU fallback.
