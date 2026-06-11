# Research: sources/mold/third-party/zlib/gzread.c

Source group: `group-007431-7b2bcbae26f1`
Grouped report: `Docs/researches/groups/group-007431-7b2bcbae26f1_research.md`

## `sources/mold/third-party/zlib/gzread.c`
Purpose: implements gzip/transparent-file reading APIs. Important internals are `gz_load()`, `gz_avail()`, `gz_look()` for gzip header sniffing vs raw copy mode, `gz_decomp()` for inflate-driven decode, `gz_fetch()`/`gz_skip()`/`gz_read()` as the core pipeline, and exported `gzread`, `gzfread`, `gzgetc`, `gzungetc`, `gzgets`, `gzdirect`, `gzclose_r`. Dependencies are `gzguts.h` and inflate APIs; risks/study notes are transparent mode fallback, concatenated gzip handling via `LOOK`, pushback buffer edge cases in `gzungetc()`, and the interface limitation that `gzread()` returns `int`.
