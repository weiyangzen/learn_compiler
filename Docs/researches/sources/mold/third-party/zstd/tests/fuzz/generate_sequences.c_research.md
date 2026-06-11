# Research: sources/mold/third-party/zstd/tests/fuzz/generate_sequences.c

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/generate_sequences.c`
- Purpose: fuzz target for `ZSTD_generateSequences()`, with follow-up validation that the generated sequences can be recompressed and decompressed correctly.
- Key symbols/config: `testRoundTrip()`, random `seqsCapacity`, `ZSTD_sequenceBound()`, `ZSTD_generateSequences()`, `ZSTD_compressSequences()`, `ZSTD_mergeBlockDelimiters()`.
- Dependencies/integration: uses `FUZZ_setRandomParameters()` to vary CCtx settings and explicitly toggles `ZSTD_c_blockDelimiters` to test both explicit and merged-sequence forms.
- Risks/study notes: only `ZSTD_error_dstSize_tooSmall` is tolerated on sequence generation failure, and only when the chosen capacity is below `ZSTD_sequenceBound(size)`; otherwise success must round-trip exactly.
