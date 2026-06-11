# Research: sources/mold/third-party/zstd/tests/fuzz/fuzz.h

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/fuzz.h`
- Purpose: shared fuzzer interface header and central documentation for compile-time fuzzing knobs.
- Key symbols/config: documents `STATEFUL_FUZZING`, `DEBUGLEVEL`, `MEM_FORCE_MEMORY_ACCESS`, `FUZZING_BUILD_MODE_UNSAFE_FOR_PRODUCTION`, and `FUZZ_THIRD_PARTY_SEQ_PROD`; declares `LLVMFuzzerTestOneInput()`.
- Dependencies/integration: lightweight common header pulled in by fuzz helpers and targets.
- Risks/study notes: this file is mostly policy/documentation; actual flag plumbing lives in `fuzz.py` and the Makefile.
