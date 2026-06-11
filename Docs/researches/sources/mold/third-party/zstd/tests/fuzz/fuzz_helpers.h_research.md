# Research: sources/mold/third-party/zstd/tests/fuzz/fuzz_helpers.h

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/fuzz_helpers.h`
- Purpose: foundational fuzzing header with assertion macros, inline portability macro, and helper declarations.
- Key symbols/config: `FUZZ_ASSERT_MSG`, `FUZZ_ASSERT`, `FUZZ_ZASSERT`, `FUZZ_STATIC`, plus `MIN`/`MAX`.
- Dependencies/integration: includes `debug.h`, `fuzz.h`, `xxhash.h`, `zstd.h`, and `fuzz_data_producer.h`; almost every fuzz target builds on this layer.
- Risks/study notes: assertions abort immediately and are always enabled, so these helpers intentionally turn semantic mismatches into hard failures.
