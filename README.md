<div align="center">

<img src="magicslate_logo.png" alt="MagicSlate Logo" width="112" height="112" />

# MagicSlate

**A 100% Offline, GPU-Accelerated Design, Presentation, Video & AI Studio for Windows**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0EA5E9?style=for-the-badge&logo=windows)](https://github.com/ShekharRoyJPG/MagicSlate/releases)
[![Offline](https://img.shields.io/badge/Network-100%25%20Offline-10B981?style=for-the-badge)](#privacy--offline-guarantee)
[![Latest Release](https://img.shields.io/github/v/release/ShekharRoyJPG/MagicSlate?style=for-the-badge&color=7C3AED&label=Download)](https://github.com/ShekharRoyJPG/MagicSlate/releases/latest)
[![Renderer](https://img.shields.io/badge/Engine-Direct3D%2012%20%2B%20Skia-6D28D9?style=for-the-badge)](#architecture--performance)

[Download Latest Release](https://github.com/ShekharRoyJPG/MagicSlate/releases/latest) · [How to Update (`.exe` Only)](#updating-magicslate) · [Offline AI Pack](#offline-ai-studio) · [Release Notes](CHANGELOG.md)

</div>

---

> **Note:** This repository publishes **official Windows binary releases, changelogs, and documentation** for MagicSlate. Source code is maintained privately.

---

## Install & Update

### First-Time Installation

1. Open the [**Latest Release**](https://github.com/ShekharRoyJPG/MagicSlate/releases/latest) page.
2. Download **`MagicSlate-Setup-v0.1.0-win64.exe`** (complete Windows x64 installer including Qt 6, FFmpeg, DirectML DLLs, fonts, ICC profiles, and all 5 offline AI models).
3. Run **`MagicSlate-Setup-v0.1.0-win64.exe`** — installs MagicSlate, Start Menu & Desktop shortcuts, `.plm` file associations, and an uninstaller.

### Updating MagicSlate (`.exe` Only)

Once MagicSlate is installed, most updates do **not** require re-downloading the full installer:

1. Download **`MagicSlate.exe`** (~50 MB) from the [Latest Release](https://github.com/ShekharRoyJPG/MagicSlate/releases/latest).
2. Replace `MagicSlate.exe` inside your MagicSlate install folder (default: `%LOCALAPPDATA%\Programs\MagicSlate\`).
3. Launch MagicSlate — your projects, preferences (`studio_prefs.json`), and installed AI models stay intact.

*(If a release updates runtime DLLs, assets, or AI model packs, the release notes will advise running the new `MagicSlate-Setup` installer.)*

---

## What MagicSlate Can Do

<table>
<tr>
<td width="50%" valign="top">

### Design & Vector Canvas
- **Multi-page artboards** with zoom, pan, grid overview, page reorder, hide/lock, and **Magic Resize** (`16:9`, `9:16`, `A4`, custom `px`/`mm`/`cm`/`in`)
- **Shapes, lines & connectors**: Rectangles, ellipses, polygons, stars, arrows, speech callouts, sticky connectors, dashed strokes, and arrowheads
- **Freehand Draw & Vector Pen**: Bezier pen tool, 5 brush styles (`Fine Pen`, `Marker`, `Highlighter`, `Neon Glow`, `Dashed`), eraser, and vector **Booleans** (`Union`, `Subtract`, `Intersect`, `Exclude`)
- **SVG Import**: Drop `.svg` files to convert them into editable vector layers
- **Color & Blending**: Solid, linear, radial, and angular/conic gradients, Skia blend modes (`multiply`, `screen`, `overlay`, `darken`, `lighten`), and Copy/Paste Style

</td>
<td width="50%" valign="top">

### Typography & Multilingual Text
- **Live inline canvas editing** (`double-click` or `F2`) and rich Inspector controls
- **Mixed-script shaping**: First-class support for English, **RTL Arabic**, and **Bengali** scripts
- **10 Text Effects**: `Shadow`, `Lift`, `Hollow`, `Outline`, `Splice`, `Echo`, `Glitch`, `Neon`, `Background Box`
- **Curved text**, letter spacing, line height, case transforms, bullet/numbered lists, underline/strikethrough, saved text styles, and **Text-to-Vector-Path**
- **Global tools**: Offline spellcheck, Find & Replace across all pages, and global Font Swap

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Photo Studio, Charts & Brand Kits
- **Formats**: PNG, JPG, WebP, GIF, and SVG import with non-destructive masks (`Circle`, `Rounded`, `Hexagon`, `Star`) & device mockups (`Laptop`, `Phone`, `Poster Frame`)
- **Adjustments**: Brightness, contrast, saturation, vibrance, warmth, clarity, blur, vignette, 6 filter presets, and **`.cube` 3D LUT** import
- **Charts & Tables**: 9 chart types (`Bar`, `Column`, `Line`, `Area`, `Pie`, `Donut`, `Scatter`, `Radar`, `Progress Ring`), **`.xlsx`** table import, and offline **QR Code** generator
- **Brand Kits & Bulk Create**: Extract palettes from photos, apply/shuffle Brand Kits in one click, and batch-generate pages from CSV

</td>
<td width="50%" valign="top">

### Video, Audio & Presentations
- **Multi-track Timeline**: Scene, Video, and Audio tracks with trim, split (`Ctrl+B`), ripple delete, reverse, speed (`0.5x–2.0x`), keyframes, and beat detection
- **Audio Post-FX**: Live WASAPI mixing, waveforms, fades, EQ presets (`Voice`, `Warm`, `Crisp`), noise reduction, and automatic music ducking
- **Subtitles & Transitions**: `.srt` subtitle import/render and `Fade`, `Slide`, `Zoom`, and `Matched Move` page transitions
- **Presenter View**: Current + Next slide preview, speaker notes, slide timer, live **Laser Pointer**, and **On-Screen Ink Drawing**

</td>
</tr>
</table>

---

## Export & Print Preflight

| Format | Details |
|---|---|
| **PNG / JPG / WebP** | Custom DPI / scale, quality slider, optional transparent background |
| **SVG** | Clean vector export with embedded images and outlined multilingual glyphs |
| **PDF (RGB & Print CMYK)** | Embedded fonts, ICC `eciCMYK_v2` CMYK conversion, bleed, and crop marks |
| **PowerPoint (`.pptx`)** | Native editable OOXML slides, text boxes, shapes, images, and speaker notes |
| **Video (`MP4` / `WebM` / `GIF`)** | LGPL FFmpeg pipeline with hardware acceleration + mixed audio |
| **Preflight & A11y Audit** | Checks low-DPI images, missing fonts, safe-zone/bleed bounds, WCAG contrast, and missing Alt descriptions |

---

## Offline AI Studio

All AI features run locally in an isolated `--ai-worker` subprocess with progress reporting, cancellation, **DirectML GPU acceleration**, and automatic **CPU fallback** — zero internet required.

| Model File (`models/`) | Capability | License |
|---|---|---|
| `bg_remove.onnx` (`u2netp`) | One-click image background cutout | Apache-2.0 |
| `upscale.onnx` (`Real-ESRGAN 2x`) | Tiled `2x` / `4x` super-resolution upscaling | BSD-3-Clause |
| `object_erase.onnx` (`LaMa`) | Mask-based object removal inpainting | Apache-2.0 |
| `txt2img/` (`SDXS-512-DreamShaper` + `TAESD`) | Offline `512×512` text-to-image generation | CreativeML OpenRAIL++-M |
| `assistant.gguf` (`Qwen2.5-0.5B-Instruct Q4_K_M`) | Schema-constrained (`llama.cpp` GBNF) poster layout & copy generator | Apache-2.0 |

---

## Architecture & Performance

- **GPU Rendering:** Skia Ganesh on Direct3D 12 (`140+ FPS` smooth pan/zoom/drag verified on 1,000-object scenes).
- **Project Format:** Single-file SQLite `.plm` documents with content-addressed BLAKE3 assets, autosave, and crash recovery.
- **No Console Popup:** Native Windows GUI subsystem executable (`MagicSlate.exe`).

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

---

## System Requirements

- **OS:** Windows 10 or Windows 11 (64-bit)
- **GPU:** DirectX 12 compatible GPU (integrated or dedicated)
- **Storage:** ~350 MB (Core app) · ~1.93 GB (Core + all 5 offline AI models)
- **Runtime:** Self-contained portable folder (`vc_redist.x64.exe` included if needed on fresh Windows installs)

---

## Privacy & Offline Guarantee

MagicSlate contains **no telemetry, no login accounts, no cloud sync, and no runtime downloads**. Every canvas tool, font, color profile, export engine, and AI model runs strictly on your machine.

---

## Third-Party Licenses

MagicSlate dynamically links **Qt 6.8.3 (LGPLv3)** and **FFmpeg 8.1.4 (LGPLv3)** shared libraries and includes permissive/OpenRAIL++ open assets and AI weights. Full attributions and license terms are provided in:

- [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)
- [FFMPEG_LGPL_LICENSE.txt](FFMPEG_LGPL_LICENSE.txt)
