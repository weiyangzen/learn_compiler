# Research: sources/mold/third-party/zstd/contrib/seekable_format/examples/seekable_decompression.c

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/seekable_format/examples/seekable_decompression.c`
- Purpose: sequential example of decompressing a byte range from a seekable archive directly from a file.
- Important symbols/deps: `ZSTD_seekable_create()`, `ZSTD_seekable_initFile()`, repeated `ZSTD_seekable_decompress()` from `[START, END)`, output to `stdout`.
- Risks/study notes: this is offset-based random-access, not frame-based extraction. It exits on any zstd or IO error, so it is a demo, not a library wrapper.
