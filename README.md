<div align="center">

<img src="magicslate_logo.png" alt="MagicSlate Logo" width="112" height="112" />

# MagicSlate

**A 100% Offline, GPU-Accelerated Design, Presentation, Video & AI Studio for Windows**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0EA5E9?style=for-the-badge&logo=windows)](https://github.com/ShekharRoyJPG/MagicSlate/releases)
[![Offline](https://img.shields.io/badge/Network-100%25%20Offline-10B981?style=for-the-badge)](#privacy--offline-guarantee)
[![Latest Release](https://img.shields.io/github/v/release/ShekharRoyJPG/MagicSlate?style=for-the-badge&color=7C3AED&label=Download)](https://github.com/ShekharRoyJPG/MagicSlate/releases/latest)
[![Renderer](https://img.shields.io/badge/Engine-Direct3D%2012%20%2B%20Skia-6D28D9?style=for-the-badge)](#architecture--performance)

[Download Latest (`v0.2.0`)](https://github.com/ShekharRoyJPG/MagicSlate/releases/latest) · [Quick `.exe` Update](#updating-magicslate-exe-only) · [Offline AI Studio](#offline-ai-studio) · [Release Notes](CHANGELOG.md)

</div>

---

> **Note:** This repository publishes **official Windows binary releases, changelogs, and documentation** for MagicSlate. Application source code is maintained privately.

---

## Install & Update

### First-Time Installation (or Upgrading AI Models from `v0.1.0`)

1. Open the [**Latest Release (`v0.2.0`)**](https://github.com/ShekharRoyJPG/MagicSlate/releases/latest) page.
2. Download **`MagicSlate-Setup-v0.2.0-win64.exe`** (complete standalone Windows x64 installer with Qt 6, FFmpeg LGPL, DirectML, ICC profiles, fonts, and all **6 offline AI models**).
3. Run **`MagicSlate-Setup-v0.2.0-win64.exe`** — installs MagicSlate, Start Menu & Desktop shortcuts, `.plm` file associations, and an uninstaller.

### Updating MagicSlate (`.exe` Only)

Once MagicSlate is installed and your runtime DLLs/AI models match the release:

1. Download **`MagicSlate.exe`** (`51.72 MB`) from the [Latest Release](https://github.com/ShekharRoyJPG/MagicSlate/releases/latest).
2. Replace `MagicSlate.exe` inside your MagicSlate install folder (default: `%LOCALAPPDATA%\Programs\MagicSlate\`).
3. Launch MagicSlate — your projects, custom themes, preferences (`studio_prefs.json`), and AI models remain intact.

*(Tip: When upgrading from `v0.1.0` to `v0.2.0`, run `MagicSlate-Setup-v0.2.0-win64.exe` once so the new `layer_split.onnx` model is installed.)*

---

## What's Inside MagicSlate (`v0.2.0`)

<table>
<tr>
<td width="50%" valign="top">

### Workspace, Canvas & Vector Studio
- **Home Hub & Quick Sizes**: Recent projects, folders, starred favorites, trash, and presets in `px`, `mm`, `cm`, or inches
- **Multi-page Artboards**: Smooth zoom/pan, bottom Page Strip, Pages Grid View, reorder/hide/lock, and **Magic Resize** (`16:9`, `9:16`, `A4`, custom)
- **Shapes, Icons & Stickers**: Readable icon-tile browser, searchable FTS5 pack library, arrows, speech callouts, and sticky connectors
- **Draw & Vector Pen Studio**: Live stroke preview, quick size (`2–40px`) & flow presets, 5 brush modes (`Fine Pen`, `Marker`, `Highlighter`, `Neon Glow`, `Dashed`), eraser, smooth Bezier curves, `Undo Node`, and vector **Booleans** (`Union`, `Subtract`, `Intersect`, `Exclude`)
- **SVG Import & Blends**: Drop `.svg` files into editable vector layers with linear/radial/conic gradients and Skia blend modes

</td>
<td width="50%" valign="top">

### Typography & Multilingual Shaping
- **Inline Canvas Editing** (`Double-Click` or `F2`) synced live with the Inspector
- **Complex-Script Engine**: First-class **English**, **RTL Arabic**, and **Bengali** shaping powered by Parley + HarfRust
- **10 Text Effects**: `Shadow`, `Lift`, `Hollow`, `Outline`, `Splice`, `Echo`, `Glitch`, `Neon`, `Background Box`
- **Curved Text & Spacing**: Bend radius, letter spacing, line height, case transforms, bullet/numbered lists, underline/strikethrough, and **Text-to-Vector-Path**
- **Global Typography Tools**: Saved text styles, offline spellcheck, Find & Replace across all pages, and one-click Font Swap

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Photo Studio, Charts, Brand Kits & Bulk Create
- **Non-Destructive Crop & Masks**: Crop photos cleanly inside custom frame masks (`Circle`, `Rounded`, `Hexagon`, `Star`) and device mockups (`Laptop`, `Phone`, `Poster Frame`)
- **Color Grading & LUTs**: Brightness, contrast, saturation, vibrance, warmth, clarity, blur, vignette, presets, and **`.cube` 3D LUT** import
- **Interactive Charts & Tables**:
  - 9 chart types (`Bar`, `Column`, `Line`, `Area`, `Pie`, `Donut`, `Scatter`, `Radar`, `Progress Ring`) with editable CSV series/categories, legend/labels/grid toggles, `$`/`%`/`K` number formats, and series colors
  - Interactive Inspector cell editor, raw CSV paste, `.xlsx` import, header/cell/text colors, font size, padding, and banded rows
- **Brand Kits & Bulk Studio**: Create/rename/delete custom kits, edit swatches & heading/body fonts, extract palettes from photos, load CSV presets, and insert `{{column}}` tags to batch-generate pages

</td>
<td width="50%" valign="top">

### Video, Audio, Voiceover & Presentations
- **Multi-track Timeline**: Scene, Video, and Audio tracks with trim, split (`Ctrl+B`), ripple delete, reverse, speed (`0.5x–2.0x`), keyframes, and beat detection
- **Live Voice Recorder & Audio FX**: Record microphone voiceover directly to a track; edit waveforms, fades, EQ (`Voice`, `Warm`, `Crisp`), noise reduction, and automatic music ducking
- **Subtitles & Transitions**: `.srt` subtitle import/render plus `Fade`, `Slide`, `Zoom`, and `Matched Move` page transitions
- **Presenter View**: Current + Next slide preview, speaker notes, slide timer, live **Laser Pointer**, and **On-Screen Ink Drawing**

</td>
</tr>
</table>

---

## Offline AI Studio

Every AI feature runs locally inside an isolated `--ai-worker` subprocess with progress tracking, cancellation, **DirectML GPU acceleration**, and automatic **CPU fallback** — zero internet required.

| Model File (`models/`) | Capability | License |
|---|---|---|
| `layer_split.onnx` (`IS-Net`) + OCR + LaMa | **Split into Layers**: decomposes flat images into editable text, segmented foreground objects, inpainted backdrop, and **Click-to-Extract** | Apache-2.0 |
| `bg_remove.onnx` (`u2netp`) | One-click image background cutout with manual brush refinement | Apache-2.0 |
| `upscale.onnx` (`Real-ESRGAN 2x`) | Tiled `2x` / `4x` super-resolution upscaling | BSD-3-Clause |
| `object_erase.onnx` (`LaMa`) | Mask-based object removal & **AI Image Expand** outpainting | Apache-2.0 |
| `txt2img/` (`SDXS-512-DreamShaper` + `TAESD`) | Offline `512×512` text-to-image generation | CreativeML OpenRAIL++-M |
| `assistant.gguf` (`Qwen2.5-0.5B-Instruct Q4_K_M`) | Schema-constrained (`llama.cpp` GBNF) layout generator, writing assistant, and captions | Apache-2.0 |

---

## Export & Print Preflight

| Format | Capabilities |
|---|---|
| **PNG / JPG / WebP** | Custom DPI / scale, quality control, transparent background, reusable **Export Presets** |
| **SVG** | Clean vector export with embedded images and outlined multilingual glyphs |
| **PDF (RGB & Print CMYK)** | Embedded fonts, ICC `eciCMYK_v2` CMYK conversion, bleed, and crop marks |
| **PowerPoint (`.pptx`)** | Editable OOXML slides, text boxes, vector shapes, images, and speaker notes |
| **Video (`MP4` / `WebM` / `GIF`)** | LGPL FFmpeg pipeline with hardware acceleration + mixed timeline audio |
| **SQLite `.plm` Projects** | Single-file BLAKE3-deduplicated archive, autosave, crash recovery, and **Version Snapshots** |
| **Preflight & A11y Audit** | Detects low-DPI images, missing fonts, safe-zone violations, WCAG contrast issues, and missing Alt text |

---

## Architecture & Performance

- **GPU Rendering:** Skia Ganesh on Direct3D 12 (`140+ FPS` UI presentation and `630+ FPS` steady canvas throughput on 1,000-object scenes).
- **UI Framework:** Native Qt 6 Quick GUI subsystem (`MagicSlate.exe`, zero console popup).
- **Headless Core:** Rust workspace (`pl-core`, `pl-render-skia`, `pl-media`, `pl-ai`, `pl-app`) backed by golden-image parity and round-trip tests.

---

## Keyboard Shortcuts

| Shortcut | Action | Shortcut | Action |
|---|---|---|---|
| `Ctrl+K` | Command Palette | `Ctrl+Z` / `Ctrl+Y` | Undo / Redo (100+ steps) |
| `Ctrl+S` / `Ctrl+O` | Save / Open `.plm` project | `Ctrl+E` | Export Dialog |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | Copy / Cut / Paste (incl. clipboard images) | `Ctrl+D` | Duplicate Selection |
| `Ctrl+G` / `Ctrl+Shift+G` | Group / Ungroup | `Ctrl+L` | Lock / Unlock Element |
| `F2` / `Double-Click` | Edit Text Inline | `Arrow Keys` | Nudge Selected Element |
| `V` / `R` / `O` / `T` / `B` / `E` | Select / Rect / Circle / Text / Brush / Eraser | `Space + Drag` | Pan Canvas |

*(All shortcuts can be viewed and customized inside Settings.)*

---

## System Requirements

- **OS:** Windows 10 or Windows 11 (64-bit)
- **GPU:** DirectX 12 compatible GPU (integrated or dedicated)
- **Storage:** ~352 MB (Core runtime & assets) · ~2.05 GB total (Core + all 6 offline AI models)
- **Dependencies:** Fully self-contained Windows bundle

---

## Privacy & Offline Guarantee

MagicSlate contains **no telemetry, no login accounts, no cloud sync, and no runtime downloads**. Every canvas tool, font, color profile, export engine, voice recorder, and AI model runs strictly offline on your PC.

---

## Third-Party Licenses

MagicSlate dynamically links **Qt 6.8.3 (LGPLv3)** and **FFmpeg 8.1.4 (LGPLv3)** shared libraries and includes permissive/OpenRAIL++ open assets and AI weights. Full attributions and license terms are provided in:

- [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)
- [FFMPEG_LGPL_LICENSE.txt](FFMPEG_LGPL_LICENSE.txt)
