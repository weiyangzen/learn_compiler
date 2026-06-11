# Research: sources/mold/third-party/zstd/tests/fuzz/dictionary_loader.c

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/dictionary_loader.c`
- Purpose: ensures that when compression succeeds with a given dictionary-loading mode/content type, decompression with the matching mode round-trips the original input.
- Key symbols/config: helper `compress()` and `decompress()` create fresh CCtx/DCtx per call; chooses between load-dictionary and ref-prefix paths, and between different `ZSTD_dictContentType_e` values.
- Dependencies/integration: leans on advanced dictionary APIs and fuzz helpers; no persistent global contexts here, unlike many other fuzzers.
- Risks/study notes: `ZSTD_dictLoadMethod_e const dlm = size = FUZZ_dataProducer_uint32Range(...)` is compact but confusing because it mutates `size` while initializing `dlm`. The test explicitly asserts raw-content dictionaries must always compress successfully.
