# Research: sources/mold/third-party/zlib/examples/zpipe.c

Source group: `group-007431-7b2bcbae26f1`
Grouped report: `Docs/researches/groups/group-007431-7b2bcbae26f1_research.md`

## `sources/mold/third-party/zlib/examples/zpipe.c`
Purpose: minimal stdin/stdout compressor-decompressor demonstrating correct streaming use of zlib. Key symbols are `CHUNK`, `SET_BINARY_MODE`, `def()`, `inf()`, `zerr()`, and `main()`; `def()` uses `deflateInit/deflate/deflateEnd`, `inf()` uses `inflateInit/inflate/inflateEnd`, and both loop until output buffer underfills. Dependencies are C stdio/string/assert and public `zlib.h`; risk/study points are that assertions encode API assumptions, output format is zlib stream not gzip/zip, and it intentionally handles only simple single-stream CLI flows.
