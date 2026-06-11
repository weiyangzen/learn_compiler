# Research: sources/mold/third-party/zstd/zlibWrapper/gzcompatibility.h

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/mold/third-party/zstd/zlibWrapper/gzcompatibility.h`
- Purpose: compatibility shim for older zlib releases, backfilling missing declarations and lightweight structs.
- Key symbols/deps: version gates on `ZLIB_VERNUM`; declares older `gz*` APIs, defines `z_off64_t` portability aliases, reintroduces `struct gzFile_s`, and prototypes `gzfread`/`gzfwrite`.
- Integration/risk/study: this file is what lets wrapper sources compile across multiple zlib baselines; the main study point is how much the wrapper depends on zlib internal ABI stability for historical versions.
