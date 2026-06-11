# Research: sources/mold/third-party/xxhash/fuzz/fuzzer.c

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/fuzz/fuzzer.c`
Purpose: minimal libFuzzer harness for the core XXH32 and XXH64 APIs. Important symbols: `LLVMFuzzerTestOneInput()` hashes arbitrary input with seed `0`; `volatile` keeps calls from being optimized away. Dependencies: only `xxhash.h`. Integration role: fuzzes basic non-streaming library entrypoints, not CLI or XXH3/128 codepaths. Risks/study notes: coverage is narrow; no streaming/stateful API exercise and no error oracle beyond “does not crash”.
