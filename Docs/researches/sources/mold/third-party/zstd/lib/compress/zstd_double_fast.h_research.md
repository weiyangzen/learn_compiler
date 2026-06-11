# Research: sources/mold/third-party/zstd/lib/compress/zstd_double_fast.h

Source group: `group-007437-3c022dcad6f0`
Grouped report: `Docs/researches/groups/group-007437-3c022dcad6f0_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstd_double_fast.h`
- Purpose: declares the double-fast table-fill and block-compression entry points and maps them to strategy macros when enabled.
- Important symbols/configuration: `ZSTD_fillDoubleHashTable()`, `ZSTD_compressBlock_doubleFast*()`, and the `ZSTD_COMPRESSBLOCK_DOUBLEFAST*` macros, which collapse to `NULL` when `ZSTD_EXCLUDE_DFAST_BLOCK_COMPRESSOR` is set.
- Dependencies: includes `../common/mem.h` and `zstd_compress_internal.h`.
- Integration role: compile-time bridge allowing strategy dispatch code to include or omit the double-fast implementation cleanly.
- Risks: feature exclusion changes these symbols to `NULL`, so callers must use the strategy-selection layer correctly rather than assuming direct availability.
- Study notes: this header mostly exists for build-time wiring, not algorithmic logic.
