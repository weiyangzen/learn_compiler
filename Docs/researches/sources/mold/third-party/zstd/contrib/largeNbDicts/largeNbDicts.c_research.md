# Research: sources/mold/third-party/zstd/contrib/largeNbDicts/largeNbDicts.c

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/largeNbDicts/largeNbDicts.c`
- **Purpose / symbols:** Benchmark tool focused on compression/decompression with very many dictionaries to study cache-miss-heavy scenarios. Major areas: generic buffer/slice abstractions, dictionary collection creation/shuffling, `compressBlocks()`, timed benchmark glue using `BMK_*`, CSV output, and CLI parsing for block sizing, dictionary counts, attach/search prefs, and aggregate metric mode.
- **Dependencies / role / risks / notes:** Depends on `util.h`, `benchfn.h`, static-linking-only zstd APIs, and `zdict.h`. Integration role is experimental performance analysis around `CDict`/`DDict` behavior and advanced `ZSTD_CCtx_params`. Risks: heavy use of `assert`/`abort`, a lot of manual ownership, and some benchmark code ignores return values from compression helpers beyond coarse error checks.
