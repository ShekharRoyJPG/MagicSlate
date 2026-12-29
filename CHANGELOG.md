# MagicSlate Changelog

## v0.1.0 — Initial Windows x64 Release

### Highlights
- **MagicSlate Studio UI**: Rebranded app identity with native Windows icon, Light/Dark/High-Contrast themes, Home Hub (`px`/`mm`/`cm`/`in` presets, starred & trash recents), Command Palette (`Ctrl+K`), Pages Grid View, Explorer Drag & Drop, and responsive Inspector layout.
- **Full Design & Typography Engine**: Multi-page D3D12 + Skia canvas, complex-script shaping (English, Arabic RTL, Bengali), curved text, 10 text effects, offline spellcheck, Text-to-Paths, SVG vector import, gradients, blend modes, vector booleans, and 5 brush variants.
- **Photo, Data & Brand Kits**: GIF import, `.cube` 3D LUTs, device mockups, photo palette extraction, 9 chart types, `.xlsx` table import, QR code generator, Brand Kits, and CSV bulk page creation.
- **Video, Audio & Presenter View**: Multi-track timeline with ripple delete, reverse, speed, beat detection, audio EQ/noise reduction/ducking, `.srt` subtitles, `Matched Move` transitions, and Presenter View with Laser Pointer & live Ink Drawing.
- **Offline Exports & Preflight**: PNG, JPG, WebP, SVG, RGB/CMYK ICC PDF (with bleed & crop marks), editable `.pptx`, MP4/WebM/GIF video, and Print/WCAG Accessibility Audit.
- **5 Bundled Offline AI Packs**: U2NetP background remover, Real-ESRGAN 2x upscaler, LaMa object eraser, SDXS-512 text-to-image diffusion, and Qwen2.5-0.5B GGUF layout assistant running in an isolated `--ai-worker` process with DirectML GPU + CPU fallback.

### Installing & Updating
- **New Install:** Run `MagicSlate-Setup-v0.1.0-win64.exe` (full standalone Windows x64 installer with all runtime libraries and offline AI models included).
- **Quick Update from an Existing Install:** Download `MagicSlate.exe` (`50.09 MB`) from the release assets and replace `MagicSlate.exe` inside your existing MagicSlate install folder.
