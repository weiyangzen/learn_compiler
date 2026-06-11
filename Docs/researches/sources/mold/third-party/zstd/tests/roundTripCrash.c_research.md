# Research: sources/mold/third-party/zstd/tests/roundTripCrash.c

Source group: `group-007454-8c1589769135`
Grouped report: `Docs/researches/groups/group-007454-8c1589769135_research.md`

## `sources/mold/third-party/zstd/tests/roundTripCrash.c`
Purpose: standalone reproducer/fuzzer helper that compresses and decompresses one input file, then intentionally crashes on corruption detection.

- Two round-trip paths exist: `roundTripTest()` uses plain `ZSTD_compress`/`ZSTD_decompress`; `cctxParamRoundTripTest()` exercises `ZSTD_CCtx_params`, multi-threading, and overlap tuning through `ZSTD_compressStream2`.
- Compression level is derived from `XXH32` of up to the first 128 bytes, producing varied but deterministic levels per input.
- `crash()` aborts under `FUZZING_BUILD_MODE_UNSAFE_FOR_PRODUCTION`, otherwise exits with the given code; `CHECK_Z` funnels zstd API errors into that path.
- File helpers reject directories and read the full file into memory before running `roundTripCheck()`.
- Integration role: targeted crash detector for fuzzing or regression reproduction outside the larger matrix runner.
- Risks: despite the comment mentioning “double free,” the visible crash path is `abort()`/`exit()`, not an actual double free. `rBuff` is allocated at compressed-bound size rather than exact source size, which is sufficient here but loosely specified.
- Study notes: `--cctxParams` is the interesting coverage switch because it exercises parameter-application code paths distinct from basic compression.
