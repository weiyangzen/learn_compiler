# Research: sources/mold/third-party/zstd/tests/fuzz/seq_prod_fuzz_example/example_seq_prod.c

Source group: `group-007451-38639d6466bc`
Grouped report: `Docs/researches/groups/group-007451-38639d6466bc_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/seq_prod_fuzz_example/example_seq_prod.c`
- Purpose: sample third-party sequence producer implementation used to validate fuzz hooks and fallback behavior.
- Important symbols:
  - `_Thread_local size_t threadLocalState` plus heap-allocated `size_t` state from `FUZZ_createSeqProdState()`.
  - `FUZZ_seqProdSetup()` / `FUZZ_seqProdTearDown()` initialize per-thread state.
  - `FUZZ_thirdPartySeqProd(...)` asserts shared state matches thread-local state, increments both, and returns `ZSTD_SEQUENCE_PRODUCER_ERROR`.
- Dependencies: `fuzz_third_party_seq_prod.h`, `ZSTD_Sequence`, libc allocation/assert.
- Integration role: deliberately fails sequence production so fuzz targets can verify `ZSTD_c_enableSeqProducerFallback` handling when third-party producers are registered.
- Risks:
  - The contract being tested is narrow: concurrency safety via monotonically matched counters and fallback-on-error.
  - If fallback is disabled, this producer guarantees failure.
- Study notes: the function ignores all sequence-generation inputs intentionally; its value is as a behavioral probe, not as a compressor component.
