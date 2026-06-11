# Research: sources/mold/third-party/zstd/lib/deprecated/zbuff_compress.c

Source group: `group-007440-7f9be2283ffe`
Grouped report: `Docs/researches/groups/group-007440-7f9be2283ffe_research.md`

## `sources/mold/third-party/zstd/lib/deprecated/zbuff_compress.c`
- Purpose: deprecated buffered streaming compression wrappers around the modern `ZSTD_CStream` API.
- Important symbols: constructors/destructor (`ZBUFF_createCCtx*`, `ZBUFF_freeCCtx`), init paths (`ZBUFF_compressInit`, `ZBUFF_compressInitDictionary`, `ZBUFF_compressInit_advanced`), streaming entrypoints (`ZBUFF_compressContinue`, `ZBUFF_compressFlush`, `ZBUFF_compressEnd`), and recommended-size wrappers.
- Integration role: translates legacy pointer-and-size-inout calling convention into `ZSTD_inBuffer`/`ZSTD_outBuffer` and forwards to `ZSTD_compressStream`, `ZSTD_flushStream`, `ZSTD_endStream`, or parameterized `ZSTD_CCtx_*` setup.
- Dependencies/configuration: requires `ZBUFF_STATIC_LINKING_ONLY` for advanced declarations, uses `error_private.h` for `FORWARD_IF_ERROR`, and depends on public parameter APIs like `ZSTD_CCtx_setParameter()` and dictionary loading.
- Risks: `ZBUFF_compressInit_advanced()` manually maps older `ZSTD_parameters` fields onto newer parameter setters; this is compatibility glue and could diverge if the modern parameter model changes. Otherwise logic is intentionally thin.
- Study notes: good reference for how older streaming wrappers adapted scalar size pointers to the newer buffer structs.
