# Research: sources/mold/third-party/zstd/lib/deprecated/zbuff_decompress.c

Source group: `group-007440-7f9be2283ffe`
Grouped report: `Docs/researches/groups/group-007440-7f9be2283ffe_research.md`

## `sources/mold/third-party/zstd/lib/deprecated/zbuff_decompress.c`
- Purpose: deprecated buffered streaming decompression wrappers around `ZSTD_DStream`.
- Important symbols: `ZBUFF_createDCtx*`, `ZBUFF_freeDCtx`, `ZBUFF_decompressInit*`, `ZBUFF_decompressContinue`, and recommended-size wrappers.
- Integration role: converts legacy `dst/src + size_t*` interface into `ZSTD_outBuffer` / `ZSTD_inBuffer` and forwards directly to `ZSTD_initDStream*` and `ZSTD_decompressStream`.
- Dependencies/configuration: includes `zstd.h` with `ZSTD_DISABLE_DEPRECATE_WARNINGS` to silence use of deprecated underlying init helpers, then includes `zbuff.h`.
- Risks: minimal wrapper logic; the main maintenance concern is preserving exact legacy semantics for partial consumption and output counts while underlying stream behavior evolves.
- Study notes: pairs with `zbuff_compress.c`; together they show the full deprecated compatibility layer is intentionally thin and delegates all real behavior to the current stream APIs.
