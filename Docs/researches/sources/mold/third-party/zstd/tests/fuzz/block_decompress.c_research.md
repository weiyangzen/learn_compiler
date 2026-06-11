# Research: sources/mold/third-party/zstd/tests/fuzz/block_decompress.c

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/block_decompress.c`
- Purpose: crash-only fuzz target for raw zstd block decompression.
- Key symbols/config: persistent `ZSTD_DCtx* dctx`, reusable output buffer `rBuf`, and `LLVMFuzzerTestOneInput()` calling `ZSTD_decompressBegin()` then `ZSTD_decompressBlock()`.
- Dependencies/integration: uses `FUZZ_dataProducer` only to randomize zero-size allocation behavior in `FUZZ_malloc_rand()`, and depends on static-linking-only zstd block APIs.
- Risks/study notes: return values are intentionally ignored; the target is asserting “must not crash,” not semantic correctness.
