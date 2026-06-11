# Research: sources/mold/third-party/zstd/contrib/largeNbDicts/Makefile

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/largeNbDicts/Makefile`
- **Purpose / configuration:** Builds the `largeNbDicts` benchmark by combining `largeNbDicts.c` with several object files borrowed from `../../programs` plus `xxhash.o` and `libzstd.a`.
- **Integration / risks / notes:** This is a standalone performance investigation harness, not normal product code. It depends on program-side utilities (`util.c`, `benchfn.c`, etc.), so it sits across library/program boundaries.
