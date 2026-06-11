# Research: sources/mold/third-party/zstd/lib/compress/zstd_preSplit.c

Source group: `group-007438-6fafc94016c0`
Grouped report: `Docs/researches/groups/group-007438-6fafc94016c0_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstd_preSplit.c`
- Purpose: Implements a heuristic pre-splitter for full 128 KB blocks, detecting likely internal content boundaries before compression.
- Important symbols/config:
  - Tunables: `BLOCKSIZE_MIN`, `THRESHOLD_*`, `HASHLENGTH`, `HASHLOG_MAX`, `CHUNKSIZE`.
  - Fingerprint model: `Fingerprint`, `FPStats`, `hash2()`, `addEvents_generic()`, `recordFingerprint_generic()`, generated `FP_RECORD(rate)` functions.
  - Distance/decision logic: `fpDistance()`, `compareFingerprints()`, `mergeEvents()`, `flushEvents()`, `removeEvents()`.
  - Split strategies: `ZSTD_splitBlock_byChunks()` and `ZSTD_splitBlock_fromBorders()`.
  - Public entry: `ZSTD_splitBlock()`.
- Dependencies: Uses `hist.h` for coarse byte histograms, memory/compiler helpers, and static workspace sizing from the header.
- Integration role: Cheap front-end heuristic that suggests where to split a fixed-size block, presumably to improve compression on mixed-content blocks.
- Risks:
  - Hard-coded to 128 KB blocks; asserts rather than graceful handling.
  - Some helpers (`flushEvents`, `removeEvents`, `BLOCKSIZE_MIN`) are effectively unused in the visible path, suggesting either dead code or incomplete evolution.
  - Heuristic thresholds are empirical; changes may impact both speed and ratio non-obviously.
- Study notes: There are two distinct heuristics: fast border comparison (`level 0`) and chunk-based rolling fingerprints (`level 1-4`). The latter varies sampling rate and hash width by level.
