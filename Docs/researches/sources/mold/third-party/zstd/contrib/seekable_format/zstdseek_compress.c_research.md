# Research: sources/mold/third-party/zstd/contrib/seekable_format/zstdseek_compress.c

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/seekable_format/zstdseek_compress.c`
- Purpose: implementation of seekable-format compression and raw seek-table serialization.
- Important symbols/deps: `ZSTD_frameLog` grows a vector of `{cSize,dSize,checksum}`; `ZSTD_seekable_CStream` wraps `ZSTD_CStream` plus frame accounting; `ZSTD_seekable_compressStream()` enforces `maxFrameSize`; `ZSTD_seekable_writeSeekTable()` serializes a skippable frame containing per-frame metadata and footer magic.
- Risks/study notes: the table writer is resumable across short output buffers via `seekTablePos`/`seekTableIndex`, which is important for true streaming. Checksums are truncated to low 32 bits of XXH64, matching the documented format.
