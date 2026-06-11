# Research: sources/mold/third-party/zlib/examples/zran.c

Source group: `group-007431-7b2bcbae26f1`
Grouped report: `Docs/researches/groups/group-007431-7b2bcbae26f1_research.md`

## `sources/mold/third-party/zlib/examples/zran.c`
Purpose: builds an index over a deflate/zlib/gzip stream for random access extraction. Important symbols are `WINSIZE`, `CHUNK`, `deflate_index_free()`, internal `add_point()`, mode constants `RAW/ZLIB/GZIP`, `deflate_index_build()`, `deflate_index_extract()`, and the `NOPRIME` fallback implementing `inflatePreface()` when `inflatePrime()` is unavailable. Dependencies are `zlib.h`, `zran.h`, stdio/stdlib/string/limits, and zlib features like `Z_BLOCK`, `inflateReset2()`, `inflateSetDictionary()`, and optionally `inflatePrime()`; risks are high per-access memory cost (`32K` dictionary per point), sensitivity to modified input after indexing, and subtle gzip multi-member and bit-offset handling that merits close study.
