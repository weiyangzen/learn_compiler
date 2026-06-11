# Research: sources/mold/third-party/zstd/tests/fuzz/decompress_dstSize_tooSmall.c

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/decompress_dstSize_tooSmall.c`
- Purpose: property test ensuring decompression of a valid frame into an undersized destination yields `ZSTD_error_dstSize_tooSmall`.
- Key symbols/config: compresses with `ZSTD_compressCCtx()`, then decompresses with `ZSTD_decompressDCtx()` and checks `ZSTD_getErrorCode()`.
- Dependencies/integration: uses fuzz producer to choose a too-small `rBufSize`, and optional third-party sequence-producer hooks for compression-side variation.
- Risks/study notes: empty input is a special case and expects success with size `0`; otherwise the test is very strict about the exact error code, which makes it a good regression sentinel for decoder error classification.
