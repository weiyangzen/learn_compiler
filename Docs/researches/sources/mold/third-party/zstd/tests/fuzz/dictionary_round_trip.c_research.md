# Research: sources/mold/third-party/zstd/tests/fuzz/dictionary_round_trip.c

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/dictionary_round_trip.c`
- Purpose: dictionary-aware round-trip fuzzer with extra determinism checks across repeated compression.
- Key symbols/config: `roundTripTest()` has two branches: a simple `ZSTD_compress_usingDict()` path and a randomized `ZSTD_compress2()` path with advanced parameters, prefix/dictionary selection, and repeated XXH64 hash comparison of compressed output.
- Dependencies/integration: uses trained dictionaries from `FUZZ_train()`, randomized parameterization from `FUZZ_setRandomParameters()`, and advanced load/ref-prefix APIs on both CCtx and DCtx.
- Risks/study notes: producer state is rolled back only in the advanced-compression path to reproduce the same parameter stream for the determinism check; this is subtle and worth tracing when changing fuzz parameter consumption.
