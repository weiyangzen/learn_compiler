# Research: sources/mold/third-party/zlib/examples/zran.h

Source group: `group-007431-7b2bcbae26f1`
Grouped report: `Docs/researches/groups/group-007431-7b2bcbae26f1_research.md`

## `sources/mold/third-party/zlib/examples/zran.h`
Purpose: public header for the random-access example API. Important declarations are `point_t`, `struct deflate_index`, and the functions `deflate_index_build()`, `deflate_index_extract()`, and `deflate_index_free()`, with `mode` storing the `inflateInit2()` windowBits mode and each point carrying a full 32 KiB history window. Integration role is to let applications reuse the example logic; main risk is ABI heaviness and portability assumptions around `off_t` and `ptrdiff_t`.
