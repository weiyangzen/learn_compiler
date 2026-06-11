# Research: sources/mold/third-party/zstd/lib/compress/zstd_double_fast.c

Source group: `group-007437-3c022dcad6f0`
Grouped report: `Docs/researches/groups/group-007437-3c022dcad6f0_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstd_double_fast.c`
- Purpose: implements the “double fast” matchfinder/block compressor variants for no-dictionary, `dictMatchState`, and ext-dict modes, plus double-hash-table filling.
- Important symbols/configuration: `ZSTD_fillDoubleHashTable*()`, `ZSTD_compressBlock_doubleFast_*`, `ZSTD_GEN_DFAST_FN`, and the public wrappers `ZSTD_compressBlock_doubleFast()`, `_dictMatchState()`, `_extDict()`. It uses both a long hash table and a short hash table (`chainTable`) and supports `minMatch` specializations 4..7.
- Dependencies: relies heavily on `zstd_compress_internal.h` helpers for hashing, counting, repcode updates, sequence storage, dictionary/window helpers, and short-cache tagged dictionary tables.
- Integration role: this is one of the strategy-specific block compressors selectable via `ZSTD_selectBlockCompressor()`. It emits `SeqStore_t` data for later entropy coding.
- Risks: many branches are optimized around pointer/index validity and intentionally use branchless or semi-branchless patterns; correctness depends on tight relationships between prefix limits, dictionary index translation, repcode validity, and complementary hash insertions after a match.
- Study notes: compare the three generic functions by dictionary mode rather than reading top-to-bottom. The main algorithmic pattern is aggressive dual-hash probing plus immediate repcode chaining after storing a match.
