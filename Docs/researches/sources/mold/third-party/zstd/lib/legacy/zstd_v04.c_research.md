# Research: sources/mold/third-party/zstd/lib/legacy/zstd_v04.c

Source group: `group-007443-94a84bfb5a8a`
Grouped report: `Docs/researches/groups/group-007443-94a84bfb5a8a_research.md`

## `sources/mold/third-party/zstd/lib/legacy/zstd_v04.c`
Purpose: single-file legacy decompressor for Zstandard v0.4 frames, extended beyond v0.3 with explicit frame-parameter parsing, dictionary-aware decompression, direct streaming, and buffered streaming (`ZBUFFv04_*`).

Important symbols/configuration:
- `ZSTD_MAGICNUMBER` is `0xFD2FB524`, identifying the v0.4 wire format.
- `ZSTD_parameters` carries parsed frame/window settings; `ZSTD_getFrameParams` reads them from the frame header.
- `struct ZSTDv04_Dctx_s` tracks FSE tables, continuity/dictionary bases (`base`, `vBase`, `dictEnd`), expected input size, header staging, literals, and streaming stage.
- Buffered streaming adds `struct ZBUFFv04_DCtx_s` with input/output ring-style buffers and state machine `ZBUFF_dStage`.
- `ZSTD_HEAPMODE` controls whether top-level `ZSTDv04_decompress` allocates a heap context or uses a stack context.

Dependencies and integration role:
- Includes `zstd_v04.h`, `../common/compiler.h`, `../common/error_private.h`, and `../common/debug.h`.
- Like v0.3, this TU embeds `MEM_*`, `BIT_*`, FSE, and HUF code rather than consuming them from separate compiled objects.
- Integrates into mold as a compatibility path for old zstd-compressed data, with both raw and buffered APIs available to callers.

Notable implementation flow:
- Header parsing is split into `ZSTD_decodeFrameHeader_Part1` and `_Part2`; v0.4 reads `windowLog` from byte 4 and rejects reserved high bits.
- `ZSTD_checkContinuity` and `ZSTD_decompress_insertDictionary` manage external dictionary / previous-output address rebasing through `base`, `vBase`, and `dictEnd`.
- `ZSTD_execSequence` handles matches that reference either current prefix or external dictionary, including cross-boundary copies.
- `ZBUFF_decompressContinue` is a staged buffered adapter over the direct streaming decoder, resizing buffers from parsed `windowLog`.

Risks:
- Top-level block-type `bt_rle` is still unsupported and returns `ERROR(GENERIC)`.
- Dictionary/prefix rebasing logic is subtle; wrong caller-side buffer continuity or dictionary lifetime would corrupt output.
- `ZBUFF` dynamically allocates both input and output buffers based on frame parameters; allocation failure is surfaced via `ERROR(memory_allocation)`.
- As in v0.3, performance-oriented copy logic (`ZSTD_wildcopy`, overlap-specialized match copy) depends on tight bounds reasoning.

Study notes:
- Compared with v0.3, the important conceptual additions are frame-parameter decoding, external dictionary support, and the buffered streaming wrapper.
- For review, focus on `ZSTD_getFrameParams`, `ZSTD_checkContinuity`, `ZSTD_execSequence`, and `ZBUFF_decompressContinue`; those are the main behavioral deltas.
