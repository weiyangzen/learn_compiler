# Research: sources/mold/third-party/zstd/examples/multiple_streaming_compression.c

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/examples/multiple_streaming_compression.c`
- Purpose/role: streaming multi-file compressor that reuses a single `ZSTD_CCtx` and stream-sized buffers from `ZSTD_CStreamInSize()` / `ZSTD_CStreamOutSize()`. `createResources_orDie()` also sets sticky CCtx parameters (`ZSTD_c_compressionLevel`, `ZSTD_c_checksumFlag`), and `compressFile_orDie()` resets only session state with `ZSTD_CCtx_reset(..., ZSTD_reset_session_only)`.
- Risks/study notes: output name buffer is manually resized and built with `memset` + `strcat`, so this is demo code rather than hardened path handling. The sticky-parameter plus per-file session reset pattern is the main integration lesson.
