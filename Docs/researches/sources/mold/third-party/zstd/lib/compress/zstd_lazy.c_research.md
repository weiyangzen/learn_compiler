# Research: sources/mold/third-party/zstd/lib/compress/zstd_lazy.c

Source group: `group-007438-6fafc94016c0`
Grouped report: `Docs/researches/groups/group-007438-6fafc94016c0_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstd_lazy.c`
- Purpose: Implements Zstd’s greedy/lazy-family block compressors and their match finders: hash-chain, binary-tree, dedicated-dictionary search (DDS), and SIMD-friendly row-hash search.
- Important symbols/config:
  - `kLazySkippingStep`: enables sparse table updates after long incompressible runs.
  - Binary-tree path: `ZSTD_updateDUBT()`, `ZSTD_insertDUBT1()`, `ZSTD_DUBT_findBestMatch()`, `ZSTD_BtFindBestMatch()`.
  - Hash-chain path: `ZSTD_insertAndFindFirstIndex_internal()`, `ZSTD_HcFindBestMatch()`.
  - Row-hash path: `ZSTD_row_*` helpers, SIMD masks via SSE2/NEON/SWAR, `ZSTD_RowFindBestMatch()`.
  - DDS path: `ZSTD_dedicatedDictSearch_lazy_loadDictionary()` and `ZSTD_dedicatedDictSearch_lazy_search()`.
  - Unified dispatch: `ZSTD_searchMax()` plus generated specializations over `(dictMode, mls, rowLog, searchMethod)`.
  - Parsing loops: `ZSTD_compressBlock_lazy_generic()` and `ZSTD_compressBlock_lazy_extDict_generic()`, wrapped by exported `greedy`, `lazy`, `lazy2`, `btlazy2` variants.
- Dependencies: Relies heavily on `ZSTD_MatchState_t`, window/dictionary fields, `ZSTD_hashPtr*`, `ZSTD_count*`, `MEM_read32`, repcode macros, `SeqStore_t`, and compile-time exclusions like `ZSTD_EXCLUDE_*`.
- Integration role: This is the core non-optimal parser for most mid-level compression strategies. It sits between low-level match-state maintenance and sequence emission via `ZSTD_storeSeq()`.
- Risks:
  - Many pointer/index invariants are only protected by asserts; correctness depends on maintained window boundaries and `iend-8` preconditions.
  - Complex mode interactions (`noDict`, `extDict`, `dictMatchState`, `dedicatedDictSearch`) make regressions easy.
  - Macro-generated specialization and manual branch shaping favor speed but complicate debugging and coverage.
  - SIMD row-hash logic depends on endianness/alignment assumptions and carefully rotated tag masks.
- Study notes: Read in layers: first `ZSTD_compressBlock_lazy_generic()`, then `ZSTD_searchMax()`, then one matchfinder backend at a time. Compare how repcode probing happens before full searches and how `ms->nextToUpdate` is advanced aggressively to skip repetitive regions.
