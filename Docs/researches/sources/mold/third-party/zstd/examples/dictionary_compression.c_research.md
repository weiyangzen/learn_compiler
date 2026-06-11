# Research: sources/mold/third-party/zstd/examples/dictionary_compression.c

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/examples/dictionary_compression.c`
- Purpose/role: example CLI for compressing multiple files with one pre-trained dictionary loaded once into a reusable `ZSTD_CDict`. Key flow is `createCDict_orDie()` -> per-file `compress()` using `ZSTD_createCCtx()` + `ZSTD_compress_usingCDict()` -> write `filename.zst`. Depends on `common.h` and public dictionary APIs from `zstd.h`.
- Risks/study notes: output naming is naive (`.zst` suffix append only) and compression loads each whole file into memory. Comments note the simple API writes dict ID and content size but not checksum; the advanced CCtx path is the extension point.
