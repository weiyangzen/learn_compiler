# Research: sources/mold/third-party/zlib/gzguts.h

Source group: `group-007431-7b2bcbae26f1`
Grouped report: `Docs/researches/groups/group-007431-7b2bcbae26f1_research.md`

## `sources/mold/third-party/zlib/gzguts.h`
Purpose: internal umbrella header for all `gz*` implementation files. Important content includes portability/configuration macros (`ZLIB_INTERNAL`, `WIDECHAR`, `NO_GZCOMPRESS`, `DEF_MEM_LEVEL`, `GZBUFSIZE`, `GT_OFF()`), fallback declarations for large-file APIs, gzip mode constants, and the full `gz_state` structure that backs `gzFile`. Integration role is central internal ABI for `gzlib.c`, `gzread.c`, `gzwrite.c`, and `gzclose.c`; risks are compile-time portability complexity, platform-specific stdio/open semantics, and the fact that external code must not depend on this header.
