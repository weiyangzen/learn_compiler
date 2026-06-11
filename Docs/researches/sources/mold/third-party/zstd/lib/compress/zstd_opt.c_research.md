# Research: sources/mold/third-party/zstd/lib/compress/zstd_opt.c

Source group: `group-007438-6fafc94016c0`
Grouped report: `Docs/researches/groups/group-007438-6fafc94016c0_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstd_opt.c`
- Purpose: Implements binary-tree-backed optimal parsing (`btopt`, `btultra`, `btultra2`), including adaptive symbol pricing, full match enumeration, optional LDM candidate injection, and shortest-path sequence selection.
- Important symbols/config:
  - Pricing constants: `ZSTD_LITFREQ_ADD`, `ZSTD_MAX_PRICE`, `ZSTD_PREDEF_THRESHOLD`, `BITCOST_*`.
  - Price/stat functions: `ZSTD_bitWeight()`, `ZSTD_fracWeight()`, `ZSTD_rescaleFreqs()`, `ZSTD_rawLiteralsCost()`, `ZSTD_litLengthPrice()`, `ZSTD_getMatchPrice()`, `ZSTD_updateStats()`.
  - Tree maintenance and match enumeration: `ZSTD_insertBt1()`, `ZSTD_updateTree_internal()`, `ZSTD_insertBtAndGetAllMatches()`, generated `ZSTD_btGetAllMatches_*()`, `ZSTD_selectBtGetAllMatches()`.
  - 3-byte side hash: `ZSTD_insertAndFindFirstIndexHash3()`.
  - LDM helpers embedded into opt parser: `ZSTD_optLdm_*`.
  - Main parser: `ZSTD_compressBlock_opt_generic()`.
  - Exported wrappers: `ZSTD_compressBlock_btopt()`, `btultra()`, `btultra2()`, and dict/extDict variants.
  - `ZSTD_initStats_ultra()`: first-pass statistics seeding for `btultra2`.
- Dependencies:
  - Uses entropy model helpers (`HUF_*`, `FSE_*`), histogram counting (`hist.h`), binary-tree match state, repcode logic, LDM raw sequence store, and `SeqStore_t`.
- Integration role: High-compression parser that evaluates multiple sequence paths instead of greedy/lazy local choices. It is the consumer of detailed match lists and adaptive coding-cost models.
- Risks:
  - Very stateful: prices, rep histories, `nextToUpdate3`, and LDM position tracking must stay synchronized.
  - The “stretch” vs. final “sequence” representation is subtle; reverse-path reconstruction is easy to break.
  - `btultra2` deliberately mutates window/base state after a warm-up pass, so assumptions about “first block only” are critical.
  - Cost heuristics mix exact table-driven bits with approximations and decompression-speed penalties; changes can shift ratio/speed unexpectedly.
- Study notes: Read in three passes: pricing/statistics, match enumeration, then `ZSTD_compressBlock_opt_generic()`. The core insight is that `opt[]` initially stores “match then literals” states, then gets rewritten backwards into real sequences.
