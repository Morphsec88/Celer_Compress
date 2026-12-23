# Closed Entropy Coder & Data Compression System

**Author / Architect:** Istvan Fejes (`Morphsec88`)  
**License:** Proprietary Closed-Source Software (`LICENSE.txt`) - **Reverse Engineering Strictly Prohibited!**

Lossless, 100% bit-exact (SHA-256 verified) file compression and restoration engine protected inside a compiled native binary Black-Box module.

## System Requirements
- Windows 10 / 11 (64-bit)
- Python 3.14 (64-bit)
- Compiled native module (`blackbox_core.cp314-win_amd64.pyd`)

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
