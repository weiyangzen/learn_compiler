# Research: sources/systemtap/m4/printf-posix.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/printf-posix.m4`
Purpose: `gt_PRINTF_POSIX` checks whether `printf` supports positional parameters like `%2$d`. Important symbols: `HAVE_POSIX_PRINTF`, cache var `gt_cv_func_printf_posix`. Dependencies: runnable test program and host-based guesses. Integration role: informs intl formatting fallback decisions. Risks/study notes: cross-compiling uses OS heuristics; positional-format support is critical for translated message ordering.
