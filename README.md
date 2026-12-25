
CelerCompress (v53.0)

Author / Architect: Istvan Fejes (Morphsec88)
Release Date: 2026-12-24
Verification: 100.00% Bit-Exact Lossless (SHA-256 Verified)
Platform: Windows (x64) — 100% Offline Native Binaries (Zero External Network Telemetry)

Verified Benchmark Results vs. Standard ZIP (Level 9)

All benchmarks were verified with full SHA-256 checksum matching between original and restored payloads:

Data Category	Test Payload	CelerCompress (.ent)	ZIP (Level 9)	Net Advantage	Restoration Integrity
Raw RGB Video Frames
	Uncompressed motion frames (0.88 MB)	89.76%	23.70%	+66.06%	100.00% (SHA-256 Match)
Uncompressed Audio (.wav)
	PCM Waveform stream (0.13 MB)	13.27%	1.32%	+11.95%	100.00% (SHA-256 Match)
Full MP4 Video Containers
	Pre-compressed H.264/MP4 (1.81–6.25 MB)	0.51% – 2.87%	0.41% – 2.49%	+0.10% to +0.38%	100.00% (SHA-256 Match)
Combined Mixed Suite
	5 heterogeneous files (13.79 MB)	6.96%	2.50%	+4.46%	100.00% (SHA-256 Match)

Verified Benchmark Results vs. Standard ZIP (Level 9)Exportálás Táblázatok-fájlba

Repository Components

• morphsec_blackbox.exe — Standalone native Windows x64 CLI executable (no Python installation required).
• blackbox_core.cp314-win_amd64.pyd — High-speed native C-extension module for Python 3.14 (Windows x64).
• blackbox_core.pyi — Type stub definitions for IDE autocompletion and static analysis.
• CelerCompress_v53_BlackBox_Release.zip — Complete packaged evaluation release.

Usage Guide


1. Standalone CLI Executable (morphsec_blackbox.exe)

• Compress File: morphsec_blackbox.exe pack input.mp4 output.ent
• Restore File: morphsec_blackbox.exe unpack output.ent restored.mp4
• Directory Benchmark: morphsec_blackbox.exe dir benchmark_suite

2. Native Python Extension (blackbox_core)

Requires Python 3.14 (64-bit) on Windows:
python
import blackbox_core

blackbox_core.pack_file("input.mp4", "output.ent")
blackbox_core.unpack_file("output.ent", "restored.mp4")
Körültekintően használja a kódot.

License & Legal Notice

Copyright (c) 2026 Istvan Fejes (Morphsec88). All Rights Reserved.
Full licensing terms are provided in LICENSE.txt. Reverse engineering, decompiling, or disassembling the native .pyd or .exe binary modules is strictly prohibited.

Commercial Licensing & Enterprise Inquiries

This release is provided strictly for non-commercial evaluation and benchmark verification. For enterprise licensing, custom SDK/API integration, or acquisition inquiries, please contact the author directly via GitHub or LinkedIn (Istvan Fejes / Morphsec88).

Verification & Documentation

The complete theoretical and architectural specification is documented in SYSTEM_DESCRIPTION.txt (held privately for IP protection).
SYSTEM_DESCRIPTION.txt SHA-256 Verification Hash:
2EBA17D563303AA136CAF74F589677C16D975954EDC3510178A679FCEEED7A9E
