# Research: sources/mold/third-party/zlib/gzclose.c

Source group: `group-007431-7b2bcbae26f1`
Grouped report: `Docs/researches/groups/group-007431-7b2bcbae26f1_research.md`

## `sources/mold/third-party/zlib/gzclose.c`
Purpose: tiny dispatcher for `gzclose()`, split into its own translation unit so callers can avoid linking unused read/write close paths. The only meaningful symbol is `gzclose(gzFile)`, which inspects `gz_state.mode` and routes to `gzclose_r()` or `gzclose_w()`, with `NO_GZCOMPRESS` collapsing to read-only close. Dependency is internal `gzguts.h`; risk is minimal, limited to reliance on internal `gzFile` layout validity.
