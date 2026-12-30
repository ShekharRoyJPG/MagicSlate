# Third-Party Licenses Ledger

> **Policy:** Intended for closed-source distribution. Every dependency, font, asset, and AI model must be logged here with its exact license and linking/compliance requirement. **No GPL or non-commercial items without explicit owner approval.**

## Core Workspace Crates (Phase 0 Verified)

| Component | Version | License | Closed-Source Compliance Notes |
|---|---|---|---|
| **Rust std / Cargo** | `1.101.0` | MIT / Apache-2.0 | Permissive. (`>= 1.92` required by `krilla 0.8.2`.) |
| **cxx / cxx-qt / cxx-qt-lib / cxx-qt-build** | `1.0` / `0.10.0` | MIT / Apache-2.0 | Permissive. Safe for proprietary builds. |
| **Qt 6 Quick (QML / Gui / Quick / Core / ShaderTools)** | `6.8.3` (`msvc2022_64`) | LGPLv3 | Dynamically linked `.dll`s; ship LGPLv3 notice + relink notes; zero GPL-only Qt modules. |
| **skia-safe** | `0.159.0` | MIT (bindings) / BSD-3-Clause (Skia) | Permissive. |
| **parley / fontique / skrifa / harfrust / icu4x** | `0.14.0` / `0.14.0` / `0.50.0` | Apache-2.0 OR MIT / Unicode-3.0 | Permissive. Pure Rust text shaping & Unicode stack. |
| **krilla** | `0.8.2` | MIT OR Apache-2.0 | Permissive. PDF export & font subsetting. |
| **lcms2** | `6.3.0` | MIT | Permissive. ICC profile & CMYK color conversion. |
| **ffmpeg-next / ffmpeg-sys-next** | `9.1.0` / `9.1.1` | WTFPL | Permissive FFmpeg bindings (dynamic DLL linkage). |
| **FFmpeg (`ffmpeg-n8.1-latest-win64-lgpl-shared-8.1`)** | `8.1.4` | **LGPLv3** | Built with `--enable-version3 --shared --disable-libx264 --disable-libx265`; dynamically linked `.dll`s (`avcodec-62.dll`, `avformat-62.dll`, `avutil-60.dll`, `swscale-9.dll`, `swresample-6.dll`). Include `D:\tools\ffmpeg\LICENSE.txt` and source offer. |
| **hayro (`hayro-interpret`, `hayro-syntax`, `vello_cpu`, `moxcms`)** *(dev-only test dependency)* | `0.10.0` | Apache-2.0 OR MIT | Permissive. Used strictly in `pl-render-skia` `[dev-dependencies]` for pure-Rust PDF rasterization in golden perceptual diff tests (not linked into release `.exe`). |
| **blake3** *(Phase 1)* | `1.8` | CC0-1.0 OR Apache-2.0 | Permissive. Content-addressed immutable asset hashing (`AssetHash`). |
| **image** *(Phase 1, `png`/`jpeg`/`webp` only)* | `0.25` | MIT OR Apache-2.0 | Permissive. Bounded untrusted local image decoding. |
| **serde / serde_json** *(Phase 1)* | `1.0` | MIT OR Apache-2.0 | Permissive. Headless document/command serialization & round-trip tests. |
| **rusqlite / libsqlite3-sys** *(Phase 2, `bundled`)* | `0.32+` / `3.x` | MIT / Public Domain | Permissive. Single-file `.plm` SQLite persistence & WAL crash recovery (zero external DLLs). |
| **zip** *(Phase 2, `deflate`)* | `2.x` | MIT | Permissive. OOXML `.pptx` archive serialization & test inspection. |
| **base64** *(Phase 2)* | `0.22` | MIT OR Apache-2.0 | Permissive. Inline SVG raster `<image>` embedding. |
| **ed25519-dalek** *(Phase 3)* | `3.0.0` | BSD-3-Clause | Permissive. Cryptographic Ed25519 signature verification for offline `.plpack` packs. |
| **linesweeper** *(Phase 3)* | `0.5.0` | MIT OR Apache-2.0 | Permissive. 2D sweep-line vector boolean operations (`Union`, `Subtract`, `Intersect`, `Exclude`). |
| **cpal** *(Phase 4)* | `0.18.2` | Apache-2.0 | Permissive. Cross-platform Windows WASAPI live multi-track PCM audio playback. |
| **ort / ort-sys** *(Phase 5)* | `2.0.0-rc.15` | MIT OR Apache-2.0 | Permissive Rust wrapper over ONNX Runtime (`directml`, `ndarray`). |
| **ONNX Runtime + DirectML** *(Phase 5)* | `1.31` API (`onnxruntime.dll`, `DirectML.dll`) | MIT | Permissive Windows GPU DirectML + CPU ONNX inference DLLs bundled alongside `paperloom.exe`. |
| **llama-cpp-2 / llama-cpp-sys-2** *(Phase 5)* | `0.1.161` | MIT OR Apache-2.0 | Permissive offline `.gguf` LLM inference & GBNF schema-constrained grammar sampling. |
| **ndarray** *(Phase 5)* | `0.17` | MIT OR Apache-2.0 | Permissive N-dimensional tensor array support for ONNX Runtime I/O. |

## Phase 0 Test Assets (`test-assets/`)

| Asset | Source | License |
|---|---|---|
| `test-assets/fonts/NotoSans-Regular.ttf` | `notofonts/notofonts.github.io` | **SIL Open Font License 1.1 (OFL-1.1)** |
| `test-assets/fonts/NotoNaskhArabic-Regular.ttf` | `notofonts/notofonts.github.io` | **SIL Open Font License 1.1 (OFL-1.1)** |
| `test-assets/fonts/NotoSansBengali-Regular.ttf` | `notofonts/notofonts.github.io` | **SIL Open Font License 1.1 (OFL-1.1)** |
| `test-assets/icc/eciCMYK_v2.icc` | European Color Initiative (ECI / Fogra59, via `LaurenzV/krilla`) | **Free redistribution (unmodified)** — Preserve copyright/source attribution (ECI & Fogra). |
| `test-assets/video/test_1080p.mp4` | Synthesized locally via FFmpeg `testsrc2` + `libopenh264` | Original generated test artifact (zero third-party media) |

## Bundled Offline AI Models (`models/`)

| File | Upstream Model / Pack | License |
|---|---|---|
| `models/bg_remove.onnx` | `u2netp.onnx` (`xuebinqin/U-2-Net`, via `danielgatis/rembg` releases) | **Apache-2.0** |
| `models/layer_split.onnx` | `isnet-general-use.onnx` (`xuebinqin/DIS`, via `danielgatis/rembg` releases) | **Apache-2.0** |
| `models/upscale.onnx` | `real_esrgan_x2.onnx` (`SceneWorks/real-esrgan-onnx` / `xinntao/Real-ESRGAN`) | **BSD-3-Clause** |
| `models/object_erase.onnx` | `lama_fp32.onnx` (`Carve/LaMa-ONNX` / `advimman/lama`) | **Apache-2.0** |
| `models/txt2img/{unet.onnx,vae_decoder.onnx,text_encoder.onnx,vocab.json,merges.txt}` | `danyalmalik/sdxs-512-dreamshaper-ONNX-WebGPU` (`IDKiro/sdxs-512-dreamshaper` + `madebyollin/taesd`) | **CreativeML OpenRAIL++-M** (`models/txt2img/LICENSE.md`) |
| `models/assistant.gguf` | `qwen2.5-0.5b-instruct-q4_k_m.gguf` (`Qwen/Qwen2.5-0.5B-Instruct-GGUF`) | **Apache-2.0** |
