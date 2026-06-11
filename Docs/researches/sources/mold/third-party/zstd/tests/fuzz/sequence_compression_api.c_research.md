# Research: sources/mold/third-party/zstd/tests/fuzz/sequence_compression_api.c

Source group: `group-007451-38639d6466bc`
Grouped report: `Docs/researches/groups/group-007451-38639d6466bc_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/sequence_compression_api.c`
- Purpose: fuzz the sequence ingestion APIs by generating arbitrary `ZSTD_Sequence` arrays, reconstructing matching source bytes, compressing via `ZSTD_compressSequences*()`, and round-tripping through decompression.
- Important symbols/configuration:
  - Large global reusable buffers: `literalsBuffer`, `generatedSrc`, `generatedSequences`, `dictBuffer`, `cdict`, `ddict`.
  - Size limits such as `ZSTD_FUZZ_GENERATED_SRC_MAXSIZE`, `ZSTD_FUZZ_MAX_NBSEQ`, `ZSTD_FUZZ_GENERATED_DICT_MAXSIZE`.
  - `generatePseudoRandomString()` seeds deterministic literals; `decodeSequences()` materializes source data from sequence metadata; `generateRandomSequences()` enforces window/block constraints, especially in `ZSTD_sf_explicitBlockDelimiters` mode.
  - `roundTripTest_compressSequencesAndLiterals()` separately exercises the literals-transfer variant and treats some errors as valid outcomes.
- Dependencies: static-linking-only Zstd symbols, `zstd_errors.h`, fuzz helpers, sequence producer hooks, raw-content CDict/DDict creation APIs.
- Integration role: high-value ABI/stability test for low-level sequence compression APIs, explicit block delimiters, dictionary attachment, sequence validation, and special-case compressor limitations.
- Risks:
  - Considerable internal state and manual source reconstruction make this target harder to reason about than ordinary round-trip fuzzers.
  - Some zero-result paths are intentionally accepted (`cannotProduce_uncompressedBlock`, `dstSize_tooSmall`), so not every input implies a strict round-trip.
  - `decodeSequences()` relies on carefully bounded offsets/window logic from `generateRandomSequences()`; bugs there could create false positives in the harness itself.
- Study notes: this file is the densest API-coverage target here. Focus on how sequence validity is synthesized relative to `windowLog`, dictionary reach-back, and explicit block boundaries.
