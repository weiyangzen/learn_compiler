# Research: sources/mold/third-party/zstd/tests/fuzz/Makefile

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/Makefile`
- Purpose: builds the fuzzing binaries, regression driver archive, and downloadable seed corpora for zstd fuzz targets.
- Key symbols/config: imports `../../lib/libzstd.mk`; defines `FUZZ_CPPFLAGS`, warning-heavy `FUZZ_EXTRA_FLAGS`, duplicated object sets for round-trip vs decompress builds, `FUZZ_TARGETS`, corpora download rules, and `regressiontest`.
- Dependencies/integration: compiles zstd library sources directly into fuzzers, includes `programs/util.c`, optional external sequence-producer object via `THIRD_PARTY_SEQ_PROD_OBJ`, and links a configurable `LIB_FUZZING_ENGINE`.
- Risks/study notes: object-name rewriting is intricate and easy to break; the `$(subst $\./,...)` transforms are suspicious-looking and worth checking if path handling changes. Fuzz builds deliberately force `-DZSTD_MULTITHREAD` and legacy support on.
