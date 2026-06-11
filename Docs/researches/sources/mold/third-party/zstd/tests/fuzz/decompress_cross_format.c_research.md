# Research: sources/mold/third-party/zstd/tests/fuzz/decompress_cross_format.c

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/decompress_cross_format.c`
- Purpose: validates equivalence between standard zstd frames and “magicless” frames for one-shot and streaming decompression.
- Key symbols/config: builds `standardSrc` by prefixing `ZSTD_MAGICNUMBER`, truncates to one frame with `ZSTD_findFrameCompressedSize()`, then toggles `ZSTD_d_format` between `ZSTD_f_zstd1` and `ZSTD_f_zstd1_magicless`.
- Dependencies/integration: depends on `ZSTD_DCtx_setParameter()` format control and shared fuzz infra for buffer sizing.
- Risks/study notes: comment explicitly assumes little-endian when copying the magic number into bytes; “magicless accepts => standard accepts” is marked in-code as a nice-to-have invariant, so it may be the more fragile side of the check.
