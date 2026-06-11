# Research: sources/mold/third-party/zstd/lib/compress/zstd_ldm.c

Source group: `group-007438-6fafc94016c0`
Grouped report: `Docs/researches/groups/group-007438-6fafc94016c0_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstd_ldm.c`
- Purpose: Implements long-distance matching (LDM): rolling-gear split detection, long-match hash tables, raw sequence generation, and block compression that interleaves LDM sequences with ordinary block compressors.
- Important symbols/config:
  - Core constants: `LDM_BUCKET_SIZE_LOG`, `LDM_MIN_MATCH_LENGTH`, `LDM_HASH_RLOG`.
  - Rolling hash state: `ldmRollingHashState_t`, `ZSTD_ldm_gear_init/reset/feed()`.
  - Parameter normalization: `ZSTD_ldm_adjustParameters()`.
  - Table sizing and capacity: `ZSTD_ldm_getTableSize()`, `ZSTD_ldm_getMaxNbSeq()`.
  - Hash table maintenance: `ZSTD_ldm_getBucket()`, `ZSTD_ldm_insertEntry()`, `ZSTD_ldm_fillHashTable()`, `ZSTD_ldm_reduceTable()`.
  - Match generation: `ZSTD_ldm_generateSequences_internal()` and chunked wrapper `ZSTD_ldm_generateSequences()`.
  - Sequence consumption: `ZSTD_ldm_skipSequences()`, `ZSTD_ldm_skipRawSeqStoreBytes()`, `maybeSplitSequence()`.
  - Compression integration: `ZSTD_ldm_blockCompress()`.
- Dependencies:
  - Uses `xxhash` for split fingerprints, `zstd_fast` / `zstd_double_fast` for pre-filling fast tables, and window helpers like `ZSTD_window_correctOverflow()` / `ZSTD_window_enforceMaxDist()`.
  - Operates on `ldmState_t`, `RawSeqStore_t`, `SeqStore_t`, `ZSTD_MatchState_t`, and `ZSTD_selectBlockCompressor()`.
- Integration role: Supplies optional precomputed long-range matches that either become mandatory sequences for non-optimal parsers or candidate matches for optimal parsers (`ms->ldmSeqStore` path).
- Risks:
  - Offset validity is subtle across chunking, extDict, and overflow correction; mistakes would yield invalid back-references.
  - `rawSeqStore` mutation (`pos`, `posInSequence`, sequence splitting) is stateful and easy to misuse across callers.
  - Performance/correctness hinge on carefully skipping overlapping repetitive matches after long runs.
- Study notes: Start with `ZSTD_ldm_blockCompress()` to see how LDM plugs into normal compression, then trace backward into sequence generation. The main mental split is “generate raw long matches” vs. “consume them while still letting normal matchfinders compress literals”.
