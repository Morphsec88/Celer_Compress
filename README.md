# CelerCompress (v52.0)

**Author / Architect:** Istvan Fejes (`Morphsec88`)  
**License:** Proprietary Closed-Source Software (`LICENSE.txt`) - **Reverse Engineering Strictly Prohibited!**

Lossless, 100% bit-exact (SHA-256 verified) file compression and restoration engine protected inside a compiled native binary Black-Box module.

## System Requirements
- Windows 10 / 11 (64-bit)
- Python 3.14 (64-bit)
- Compiled native module (`blackbox_core.cp314-win_amd64.pyd`)

## Release Binaries
- **`morphsec_blackbox.exe`** — Standalone command-line executable (no Python installation required).
- **`blackbox_core.cp314-win_amd64.pyd`** — Native Windows C-binary extension module for Python 3.14 integration.

## Verified Benchmark Results (100% SHA-256 Bit-Exact)
All benchmarks were verified with full SHA-256 checksum matching between original and restored payloads:

| Data Category | Test Payload | Net Size Reduction | Restoration Integrity |
| :--- | :--- | :--- | :--- |
| **MP4 Video Headers** | `16 KB` metadata/container zones | **`+71.45%` to `+93.41%`** | `100.00%` (SHA-256 Match) |
| **Full MP4 Video Containers** | `808 KB – 1 MB` pre-compressed MP4 | **`+1.56%` to `+3.10%`** | `100.00%` (SHA-256 Match) |
| **High-Entropy Pre-Compressed** | Saturated media streams | **`0.00%` (Zero-Loss Bypass)** | `100.00%` (SHA-256 Match) |
| **Plain Text Documents** | English technical text (`.txt`) | **`+25.13%` to `+27.58%`** | `100.00%` (SHA-256 Match) |
| **Structured Raw Bitmaps** | Uncompressed `.bmp` frames | **`+99.50%` (`196 KB -> 804 B`)** | `100.00%` (SHA-256 Match) |

## Usage Guide

Import the compiled `blackbox_core` module directly in Python or run from Command Prompt (`CMD`):

### Compress a file:
```cmd
python -c "import blackbox_core; print(blackbox_core.pack_file('input.mp4', 'output.ent'))"
```

### Restore (Decompress) a file:
```cmd
python -c "import blackbox_core; print(blackbox_core.unpack_file('output.ent', 'restored.mp4'))"
```

## License & Legal Notice
- Copyright (c) 2026 **Istvan Fejes (Morphsec88)**. All Rights Reserved.
- Full licensing terms are provided in `LICENSE.txt`. **Reverse engineering, decompiling, or disassembling the native `.pyd` binary module is strictly prohibited.**

## Verification & Documentation
- The complete theoretical and architectural specification is documented in `SYSTEM_DESCRIPTION.txt`.
- **SYSTEM_DESCRIPTION.txt SHA-256 Verification Hash:**
```text
F33265F2026CE8428A27E11B724B964D1864F474FF46EDDF8D126644F44F3FCC
```
