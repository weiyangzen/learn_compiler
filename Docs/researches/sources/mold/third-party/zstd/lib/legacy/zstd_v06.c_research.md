# Research: sources/mold/third-party/zstd/lib/legacy/zstd_v06.c

Source group: `group-007445-d849bca405cf`
Grouped report: `Docs/researches/groups/group-007445-d849bca405cf_research.md`

## `sources/mold/third-party/zstd/lib/legacy/zstd_v06.c`
- Purpose: amalgamated legacy Zstandard v0.6 decompressor implementation. It embeds low-level memory helpers, FSE v0.6 decode, HUF v0.6 decode, frame/block parsing, dictionary loading, and buffered streaming decode (`ZBUFFv06_*`) in one translation unit.
- Important symbols/configuration:
  - Memory/bitstream layer: `MEM_readLE16/32/64`, `MEM_readLEST`, `BITv06_DStream_t`, `BITv06_initDStream`, `BITv06_reloadDStream`.
  - FSE decode path: `FSEv06_readNCount`, `FSEv06_buildDTable`, `FSEv06_decompress_usingDTable`, `FSEv06_decompress`.
  - HUF decode path: `HUFv06_readStats`, `HUFv06_readDTableX2/X4`, `HUFv06_decompress1X2/1X4/4X2/4X4`, selector `HUFv06_decompress`.
  - Zstd decode core: `ZSTDv06_DCtx_s`, `ZSTDv06_decompressBegin`, `ZSTDv06_getFrameParams`, `ZSTDv06_decompressFrame`, `ZSTDv06_decompressBlock_internal`, `ZSTDv06_decompressSequences`, `ZSTDv06_execSequence`.
  - Streaming/buffered API state machines: `ZSTDv06_dStage`, `ZBUFFv06_dStage`, `ZSTDv06_decompressContinue`, `ZBUFFv06_decompressContinue`.
  - Compile-time knobs/constants: `ZSTDv06_HEAPMODE`, `ZSTDv06_BLOCKSIZE_MAX` (128 KiB), `ZSTDv06_FRAMEHEADERSIZE_MAX`, `FSEv06_MAX_TABLELOG`, `HUFv06_MAX_TABLELOG`, `ZSTDv06_DICT_MAGIC`.
- Dependencies:
  - Public API contract from `zstd_v06.h`.
  - Error helpers from `../common/error_private.h`: `ERR_isError`, `ERR_getErrorName`, `ERROR(...)`.
  - Compiler macros from `../common/compiler.h`.
  - Standard C library for `memcpy`, `memmove`, `memset`, `malloc`, `free`.
- Integration role:
  - Provides legacy decode compatibility for external consumers that must read zstd 0.6 frames/dictionaries.
  - Dictionary support is split between raw-content dictionaries and entropy-bearing dictionaries via `ZSTDv06_decompress_insertDictionary`.
  - Block decompression reuses HUF for literals and FSE for sequence tables; `ZSTDv06_DCtx_s` caches these tables for repeated/streaming decode.
  - `ZBUFFv06_*` wraps blockwise decode into partial-input / partial-output buffering with size hints.
- Risks:
  - Explicit unsupported cases remain: block type `bt_rle` returns `ERROR(GENERIC)` in frame and streaming decode.
  - Heavy pointer arithmetic and overlap-sensitive copy logic in `ZSTDv06_execSequence`; correctness depends on exact bounds and continuity tracking.
  - Legacy format/parser code accepts exact-size inputs only in several places; malformed or truncated data paths are numerous and security-relevant.
  - Context copy intentionally skips workspace buffers in `ZSTDv06_copyDCtx`; safe only because literals/header workspaces are regenerated later.
  - Uses architecture-sensitive fast paths (`MEM_32bits`, `MEM_64bits`, `FORCE_INLINE`), so portability depends on these assumptions holding.
- Study notes:
  - Read top-down as layers: `mem` -> `bitstream` -> `FSE/HUF` -> `ZSTDv06_*` block/frame decode -> `ZBUFFv06_*`.
  - The literal section parser in `ZSTDv06_decodeLiteralsBlock` is the key format decoder for block payloads.
  - Sequence decoding is split cleanly into table-header decode (`ZSTDv06_decodeSeqHeaders`), symbol extraction (`ZSTDv06_decodeSequence`), and match/literal materialization (`ZSTDv06_execSequence`).
  - `ZSTDv06_checkContinuity` and dictionary base/vBase/dictEnd handling are central to understanding external dictionary and streaming window behavior.
  - `ZSTDv06_findFrameSizeInfoLegacy` is metadata-only traversal: useful for callers needing compressed-frame span and loose decompressed upper bound without full decode.
