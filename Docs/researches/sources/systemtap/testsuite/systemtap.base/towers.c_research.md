# Research: sources/systemtap/testsuite/systemtap.base/towers.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.base/towers.c`
- Purpose/integration: full non-inline Towers of Hanoi benchmark-style target; `towers()` initializes state and solves a 14-disk puzzle, and `main()` repeats it `LOOP` times.
- Key points/risks/study: `LOOP` defaults to 500 and is the main config hook; dependencies are minimal libc printing; compared with `stmt_rel_user.c`, this version gives stable callable symbols for profiling/backtrace tests rather than inline-heavy statement coverage.
