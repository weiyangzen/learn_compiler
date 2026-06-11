# Research: sources/systemtap/testsuite/systemtap.base/at_var.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/at_var.c`
- Fixture for variable observation at statement/function boundaries, with both a global struct field and a stack array of `timeval`.
- Important symbols: global `foo.bar`, `sub`, and `main`; `asm volatile("" : : "m"(foo.bar))` prevents newer GCC from eliding/delaying the store.
- Integration role: tests `@var` access to globals/locals across call boundaries and after side-effecting libc calls (`utimes`).
- Risks/study notes: comments document expected values (`42`, `40`), so probe timing is part of the contract.
