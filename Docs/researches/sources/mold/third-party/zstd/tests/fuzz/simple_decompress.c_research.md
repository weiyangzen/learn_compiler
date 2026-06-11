# Research: sources/mold/third-party/zstd/tests/fuzz/simple_decompress.c

Source group: `group-007451-38639d6466bc`
Grouped report: `Docs/researches/groups/group-007451-38639d6466bc_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/simple_decompress.c`
- Purpose: ensure one-shot decompression over arbitrary bytes never crashes, and validate header-declared content size when decompression succeeds.
- Important symbols/configuration:
  - `ZSTD_STATIC_LINKING_ONLY` to access `ZSTD_findDecompressedSize()`.
  - Output buffer size is randomized in `[0, 10 * size]`.
  - Successful decode triggers consistency checks against `ZSTD_findDecompressedSize()`.
- Dependencies: `zstd.h`, fuzz helpers, `fuzz_data_producer.h`.
- Integration role: basic decompressor hardening target, with a lightweight semantic check on parsed frame size metadata.
- Risks:
  - `10 * size` can still be smaller than true decompressed size; that is expected and part of the fuzz surface.
  - `ZSTD_findDecompressedSize()` may return `UNKNOWN`, so validation is conditional rather than strict.
- Study notes: unlike the round-trip targets, this one treats arbitrary input as potentially compressed and only asserts metadata consistency on success.
