# CelerCompress (v53.0)
**Author / Architect:** Istvan Fejes (Morphsec88)  
**Release Date:** 2026-12-24  
**Verification:** 100.00% Bit-Exact Lossless (SHA-256 Verified)

---

## Verified Benchmark Results vs. Standard ZIP (Level 9)
All benchmarks were verified with full SHA-256 checksum matching between original and restored payloads:

| Data Category | Test Payload | CelerCompress (.ent) | ZIP (Level 9) | Net Advantage | Restoration Integrity |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Raw RGB Video Frames** | Uncompressed motion frames (0.88 MB) | **89.76%** | 23.70% | **+66.06%** | 100.00% (SHA-256 Match) |
| **Uncompressed Audio (.wav)** | PCM Waveform stream (0.13 MB) | **13.27%** | 1.32% | **+11.95%** | 100.00% (SHA-256 Match) |
| **Full MP4 Video Containers** | Pre-compressed H.264/MP4 (1.81-6.25 MB) | **0.51% - 2.87%** | 0.41% - 2.49% | **+0.10% to +0.38%** | 100.00% (SHA-256 Match) |
| **Combined Mixed Suite** | 5 heterogeneous files (13.79 MB) | **6.96%** | 2.50% | **+4.46%** | 100.00% (SHA-256 Match) |

---

## Usage Guide
- **Command Line Compress:** `python celer_compress.py pack input.mp4 output.ent`
- **Command Line Restore:** `python celer_compress.py unpack output.ent restored.mp4`
- **Directory Benchmark:** `python celer_compress.py dir uj_teszt`
- **Python API:** `import celer_compress; celer_compress.pack_file("input.mp4", "output.ent")`
- **Compile Native C-Binary (.exe / .pyd):** `pip install nuitka && python -m nuitka --onefile celer_compress.py`

---

## License & Legal Notice
Copyright (c) 2026 Istvan Fejes (Morphsec88). All Rights Reserved.  
Full licensing terms are provided in `LICENSE.txt`. Reverse engineering, decompiling, or disassembling the native `.pyd` or `.exe` binary modules is strictly prohibited.

## Verification & Documentation
The complete theoretical and architectural specification is documented in `SYSTEM_DESCRIPTION.txt`.  
**`SYSTEM_DESCRIPTION.txt` SHA-256 Verification Hash:**  
`2EBA17D563303AA136CAF74F589677C16D975954EDC3510178A679FCEEED7A9E`
