# Research: sources/mold/third-party/zstd/tests/zstreamtest.c

Source group: `group-007455-a76e74455861`
Grouped report: `Docs/researches/groups/group-007455-a76e74455861_research.md`

## `sources/mold/third-party/zstd/tests/zstreamtest.c`
Purpose: large standalone test/fuzz harness for zstd streaming compression/decompression APIs. It mixes deterministic unit tests (`basicUnitTests`) with randomized stress loops (`fuzzerTests`, `fuzzerTests_newAPI`) and validates both legacy/simple stream APIs and newer `ZSTD_compressStream2`/`CCtxParams` flows.

Important symbols/configuration:
- Test controls: `nbTestsDefault`, `g_cLevelMax_smallTests`, `FUZ_COMPRESSIBILITY_DEFAULT`, `g_displayLevel`, `g_clockTime`.
- Error/reporting helpers: `CHECK`, `CHECK_Z`, `CHECK_RET`, `CHECK_RET_Z`, `DISPLAYLEVEL`, `DISPLAYUPDATE`.
- RNG/utilities: `FUZ_rand()`, `FUZ_rLogLength()`, `FUZ_randomLength()`, `FUZ_randomClampedLength()`.
- Dictionary helpers: `buffer_t`, `FUZ_createDictionary()`, `FUZ_freeDictionary()`.
- Param verification: `getCCtxParams()`, `badParameters()` ensure compression parameter state is preserved across operations.
- Sequence/external producer coverage: `SEQ_roundTrip()`, `SEQ_generateRoundTrip()`, plus `zstreamSequenceProducer` / `EMF_testCase` integration from `external_matchfinder.h`.

Dependencies:
- Internal zstd headers and test utilities: `zstd.h`, `zstd_errors.h`, `zdict.h`, `datagen.h`, `seqgen.h`, `util.h`, `timefn.h`, `mem.h`, `external_matchfinder.h`.
- XXH for checksums and deterministic validation.
- Uses `ZSTD_STATIC_LINKING_ONLY` / `XXH_STATIC_LINKING_ONLY`, so it intentionally exercises non-public/static-linking APIs.

Integration role:
- Regression net for streaming behavior, dictionaries, prefixes, stable buffer contracts, block-size limits, multi-threading, sequence validation, external sequence producer API, magicless mode, and known bug repros encoded as raw compressed byte sequences.
- `main()` exposes CLI selection for seed, start test, duration, compressibility, verbosity, and API mode (`--newapi`).

Risks:
- Heavy reliance on internal/static APIs means this file is sensitive to upstream ABI/API churn.
- Many tests encode exact behavioral expectations on context reuse, parameter persistence, and specific error codes; small semantic changes in libzstd can break it noisily.
- Memory ownership is manual and broad; cleanup is centralized with `goto`, so future edits can easily leak or skip resets.
- Fuzz loops mutate compressed buffers and intentionally test invalid states; false positives are possible if auxiliary helpers drift.

Study notes:
- `basicUnitTests()` is the best map of supported stream semantics; read it as a catalog of expected API contracts.
- `fuzzerTests_newAPI()` is the most useful section for understanding `CCtxParams`, opaque parameter setting, determinism expectations, and interplay of dictionaries/prefixes with resets.
- The raw-byte bug repro cases near the end document historically fragile decoder paths better than comments elsewhere.
