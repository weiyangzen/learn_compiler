# Research: sources/mold/third-party/zstd/lib/compress/zstd_lazy.h

Source group: `group-007438-6fafc94016c0`
Grouped report: `Docs/researches/groups/group-007438-6fafc94016c0_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstd_lazy.h`
- Purpose: Public internal header for the lazy/greedy compressor family.
- Important symbols/config:
  - `ZSTD_LAZY_DDSS_BUCKET_LOG`: DDS bucket expansion factor.
  - `ZSTD_ROW_HASH_TAG_BITS`: row-hash tag width.
  - Declares helpers for table maintenance: `ZSTD_insertAndFindFirstIndex()`, `ZSTD_row_update()`, `ZSTD_dedicatedDictSearch_lazy_loadDictionary()`, `ZSTD_preserveUnsortedMark()`.
  - Declares all block-compressor entry points for greedy/lazy/lazy2/btlazy2 across no-dict, extDict, dictMatchState, DDS, and row-hash variants.
  - Maps unavailable strategies to `NULL` via `ZSTD_COMPRESSBLOCK_*` macros when excluded at build time.
- Dependencies: Includes `zstd_compress_internal.h`; consumers depend on these declarations to populate strategy dispatch tables.
- Integration role: Defines the contract between strategy selection code and the lazy-family implementations in `zstd_lazy.c`.
- Risks:
  - Large surface area of mode-specific entry points means macro mismatches or exclusion-guard mistakes can silently break strategy dispatch.
  - `NULL` macro aliases require callers to honor build-configuration constraints.
- Study notes: Use this file as an index of supported lazy-family variants; then map each declared function to the generic backend in `zstd_lazy.c`.
