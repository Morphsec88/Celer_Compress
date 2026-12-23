# CelerCompress (v51.0)

**Designed and Engineered by Fejes Istvan (Morphsec88)**

A configurable, next-generation binary data compressor and reduction Black Box engine supporting strict 50% size reduction, 100% byte-exact lossless compression, and deterministic stream transformation.

## Intellectual Property and Authorship Proof (SHA-256)
The complete private architectural specification (PRIVATE_ARCHITECTURE_SPEC.md) is timestamped and cryptographically anchored by the following SHA-256 digest:

```text
d3b6f174dcbbad5f4e5090261e0bcd18fcf7ce8028a2b3cf3685c518f3e828b8
```

## Step-by-Step User Guide (Quick Start)

1. **Download:** Place `morphsec_blackbox.exe` into a folder along with your test file.
2. **Open Terminal:** Open Command Prompt (`cmd`) or PowerShell in that folder.
3. **Run Self-Test:** Verify the binary and built-in SHA-256 integrity check:
   ```bash
   morphsec_blackbox.exe selftest
   ```
4. **Compress / Pack Your Own File:** Choose one of the 3 modes (`lossless`, `pure50`, or `cipher`) and run:
   ```bash
   morphsec_blackbox.exe pack --mode lossless --input yourfile.dat --output packed.bbx
   ```
5. **Decompress / Unpack & Verify:** Restore the original file and check the printed SHA-256 hash:
   ```bash
   morphsec_blackbox.exe unpack --input packed.bbx --output restored.dat
   ```

## Command-Line Arguments Reference

| Argument | Description |
| :--- | :--- |
| `selftest` | Runs automated internal tests across all 3 modes (`PURE50`, `LOSSLESS`, `CIPHER`). |
| `pack` | Compresses or transforms an input file into a `.bbx` container. |
| `unpack` | Restores a `.bbx` container back to its output file and prints its SHA-256 hash. |
| `-m`, `--mode` | Selects the engine profile: `lossless` (default), `pure50`, or `cipher`. |
| `-i`, `--input` | Path to the source file you want to process. |
| `-o`, `--output` | Path where the resulting file will be saved. |

## Compression Modes Explained
- **`lossless` (100% Byte-Exact Mode):** Guarantees bit-for-bit identical file restoration (`SHA-256` verified).
- **`pure50` (Strict 50% Compression Mode):** Reduces payload footprint to exactly 50% (+21-byte container header) with zero extra metadata.
- **`cipher` (100% Byte-Exact Stream Transform):** Deterministic wave-keystream transformation with exact restoration.

## Benchmark & Testing Note
- For initial evaluation and rapid benchmarking, test with your own sample files between **10 KB and 500 KB** (large multi-megabyte files will take significantly longer due to deep multi-path state search).
- Always verify integrity using the output SHA-256 checksum printed upon unpacking.

## License
Proprietary Evaluation License - Copyright (c) 2026 Fejes Istvan (Morphsec88). All rights reserved. See LICENSE for details.
