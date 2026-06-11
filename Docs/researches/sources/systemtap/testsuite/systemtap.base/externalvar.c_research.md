# Research: sources/systemtap/testsuite/systemtap.base/externalvar.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/externalvar.c`
- Executable half of a library/executable global-variable test.
- Important symbols: exported globals `exevar_*`, heap struct `exe_s`, corresponding statics, and `main_call`/`lib_main`.
- Integration role: tests probing externally visible variables and nested struct/pointer data from the main executable.
- Study note: inline `asm("nop" : "=r"... )` keeps assigned values live and harder to optimize away.
