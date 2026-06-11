# Research: sources/mold/third-party/zstd/tests/fuzz/simple_compress.c

Source group: `group-007451-38639d6466bc`
Grouped report: `Docs/researches/groups/group-007451-38639d6466bc_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/simple_compress.c`
- Purpose: ensure one-shot compression never crashes when destination capacity is randomly undersized.
- Important symbols:
  - Reused global `ZSTD_CCtx *cctx`.
  - `bufSize` is randomized in `[0, ZSTD_compressBound(size)]`.
  - Compression level comes from shared bounds `kMinClevel` / `kMaxClevel`.
- Dependencies: `zstd.h`, `zstd_errors.h`, `zstd_helpers.h`, fuzz helpers/data producer.
- Integration role: negative-path coverage for `ZSTD_compressCCtx()`, asserting that failures collapse to `ZSTD_error_dstSize_tooSmall`.
- Risks:
  - This target assumes any error is specifically destination-too-small; if future parameter/state interactions introduce additional errors, the assertion will fail.
- Study notes: intentionally minimal; it probes API robustness rather than correctness of compressed output.
