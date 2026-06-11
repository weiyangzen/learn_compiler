# Research: sources/mold/third-party/zstd/tests/fuzz/simple_round_trip.c

Source group: `group-007451-38639d6466bc`
Grouped report: `Docs/researches/groups/group-007451-38639d6466bc_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/simple_round_trip.c`
- Purpose: fuzz standard one-shot compression/decompression round trips, including determinism checks and in-place decompression margin validation.
- Important symbols:
  - `getDecompressionMargin()` compares runtime `ZSTD_decompressionMargin()` with macro-derived `ZSTD_DECOMPRESSION_MARGIN()` when block-size conditions allow.
  - `roundTripTest()` has two compression modes: fully randomized parameters via `FUZZ_setRandomParameters()` or simple level-based `ZSTD_compressCCtx()`.
  - Determinism is checked by recompressing and comparing size plus `XXH64` hash of compressed output.
- Dependencies: fuzz helpers, `zstd_helpers.h`, data producer, third-party sequence producer hooks via parameter randomization.
- Integration role: broad core-compressor regression target covering frame parameters, decoder block-size limits, deterministic output, and in-place decode safety.
- Risks:
  - Determinism expectations rely on rollback of producer entropy and stable compressor state; any hidden nondeterminism will surface here.
  - The “superblock expansion” test is disabled, so that risk area is documented but currently untested.
- Study notes: this file is a central end-to-end harness for ordinary Zstd behavior, especially around parameterized compression and decompression-margin logic.
