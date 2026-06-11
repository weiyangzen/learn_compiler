# Research: sources/mold/third-party/zstd/tests/fuzz/dictionary_decompress.c

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/dictionary_decompress.c`
- Purpose: crash-only fuzz target for dictionary-based decompression APIs.
- Key symbols/config: trains a `FUZZ_dict_t`, optionally materializes a `ZSTD_DDict`, otherwise loads or references the dictionary/prefix directly on `dctx`, then decompresses arbitrary input into a random-sized buffer.
- Dependencies/integration: relies on `FUZZ_train()`/`zstd_helpers.h` and advanced dictionary/prefix APIs such as `ZSTD_DCtx_loadDictionary_advanced()` and `ZSTD_DCtx_refPrefix_advanced()`.
- Risks/study notes: it does not verify output correctness, only decoder robustness; dictionary bytes are derived from the fuzz input prefix, but the compressed input itself is not constrained to match that dictionary.
