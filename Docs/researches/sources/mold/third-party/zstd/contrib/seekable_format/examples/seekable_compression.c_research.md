# Research: sources/mold/third-party/zstd/contrib/seekable_format/examples/seekable_compression.c

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/seekable_format/examples/seekable_compression.c`
- Purpose: sequential example of producing a seekable archive with the high-level seekable streaming API.
- Important symbols/deps: `ZSTD_seekable_createCStream()`, `ZSTD_seekable_initCStream()`, `ZSTD_seekable_compressStream()`, `ZSTD_seekable_endStream()`, frame-size CLI argument.
- Risks/study notes: `toRead` is driven by the API’s returned size hint, showing intended caller flow. Output filename is simply input plus `.zst`.
