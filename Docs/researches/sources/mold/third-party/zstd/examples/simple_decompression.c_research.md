# Research: sources/mold/third-party/zstd/examples/simple_decompression.c

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/examples/simple_decompression.c`
- Purpose/role: minimal whole-buffer decompression example using `ZSTD_decompress()`. It reads frame content size from the header with `ZSTD_getFrameContentSize()`, allocates exactly that much, and validates returned decompressed size against the header.
- Risks/study notes: only works when the compressed frame stored original size; otherwise it aborts. It decodes into memory only and does not emit the restored bytes, so it is more a validation sample than a usable decompression tool.
