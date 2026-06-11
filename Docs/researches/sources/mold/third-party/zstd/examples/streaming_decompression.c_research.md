# Research: sources/mold/third-party/zstd/examples/streaming_decompression.c

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/examples/streaming_decompression.c`
- Purpose/role: streaming decompressor that reads one or more concatenated zstd frames from a file and writes decompressed bytes to `stdout`. Core APIs are `ZSTD_DStreamInSize()`, `ZSTD_DStreamOutSize()`, `ZSTD_createDCtx()`, and `ZSTD_decompressStream()`.
- Risks/study notes: `fout` is `stdout` but is still passed to `fclose_orDie()`, which closes standard output; acceptable for a short-lived CLI, but notable if adapted elsewhere. It treats nonzero final `lastRet` at EOF as truncation, which is the key correctness check to keep.
