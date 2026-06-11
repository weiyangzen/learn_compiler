# Research: sources/mold/third-party/zstd/tests/fuzz/zstd_helpers.c

Source group: `group-007451-38639d6466bc`
Grouped report: `Docs/researches/groups/group-007451-38639d6466bc_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/zstd_helpers.c`
- Purpose: shared fuzz utility implementation for randomized Zstd parameter generation, optional sequence-producer registration, and quick dictionary training.
- Important symbols/configuration:
  - Global compression bounds `kMinClevel = -3`, `kMaxClevel = 19`.
  - `FUZZ_randomCParams()`, `FUZZ_randomFParams()`, `FUZZ_randomParams()` generate constrained random parameter structs.
  - `FUZZ_setRandomParameters()` applies a large surface of `ZSTD_cParameter` knobs, including LDM, worker/rsyncable settings, row match finder, dict attach mode, block splitting, max block size, repcode resolution, source-size hints, and target block size.
  - `setSequenceProducerParams()` registers either third-party or built-in `simpleSequenceProducer`; fallback behavior depends on `FUZZ_THIRD_PARTY_SEQ_PROD`.
  - `FUZZ_train()` builds a fastCover dictionary from random slices of the source.
- Dependencies: static-linking-only Zstd/Zdict APIs, `sequence_producer.h`, fuzz helpers, data producer, optional third-party sequence producer hooks.
- Integration role: central configuration layer shared by many fuzz targets; it determines much of the variability and coverage breadth across the suite.
- Risks:
  - Heavy parameter randomization can generate edge combinations that are valid but difficult to reproduce without the original input and producer state.
  - `FUZZ_train()` optimizes for speed, not dictionary quality; it is intentionally unsuitable for production.
  - Sequence-producer registration changes compressor behavior materially, so target results can differ sharply depending on compile-time flags.
- Study notes: this file is the main “coverage amplifier.” Understanding which parameters are randomized here is essential for interpreting failures in the dependent fuzz targets.
