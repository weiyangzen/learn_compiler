# Research: sources/mold/third-party/zstd/contrib/seekable_format/zstdseek_decompress.c

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/seekable_format/zstdseek_decompress.c`
- Purpose: implementation of seekable-format table parsing, random-access decompression, and direct seek-table queries.
- Important symbols/deps: platform-specific large-file seeking support (`LONG_SEEK`), callback adapters for FILE and memory, `ZSTD_seekable_loadSeekTable()`, binary search in `ZSTD_seekTable_offsetToFrameIndex()`, and offset-based `ZSTD_seekable_decompress()`.
- Risks/study notes: stateful decompression reuses `ZSTD_DStream` and buffered input across consecutive reads for the same frame, which is the main performance feature. Robustness logic includes checksum verification, table validation, and a `ZSTD_SEEKABLE_NO_OUTPUT_PROGRESS_MAX` guard to avoid infinite loops on malformed input.
