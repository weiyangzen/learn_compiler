# Research: sources/mold/third-party/zstd/examples/dictionary_decompression.c

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/examples/dictionary_decompression.c`
- Purpose/role: inverse example using one shared `ZSTD_DDict` to decode multiple files entirely in memory. Important symbols are `createDict_orDie()`, `decompress()`, `ZSTD_getFrameContentSize()`, `ZSTD_getDictID_fromDDict()`, `ZSTD_getDictID_fromFrame()`, and `ZSTD_decompress_usingDDict()`.
- Risks/study notes: this requires frames with known content size in the header and explicitly rejects `ZSTD_CONTENTSIZE_UNKNOWN`. It verifies frame dict ID before decode, which is a good study point for understanding zstd dictionary framing expectations.
