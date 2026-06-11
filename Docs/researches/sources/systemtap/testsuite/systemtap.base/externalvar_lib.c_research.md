# Research: sources/systemtap/testsuite/systemtap.base/externalvar_lib.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/externalvar_lib.c`
- Library half of the external variable test.
- Important symbols: `libvar`, `lib_s`, statics, `lib_call`, `lib_main`.
- Integration role: provides exported library-side globals/heap objects for cross-object variable access tests.
- Same anti-optimization `asm("nop"... )` pattern as the executable half.
