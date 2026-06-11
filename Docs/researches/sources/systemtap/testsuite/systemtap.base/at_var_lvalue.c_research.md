# Research: sources/systemtap/testsuite/systemtap.base/at_var_lvalue.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/at_var_lvalue.c`
- Similar to `at_var.c` but calls `sub` three times, making repeated lvalue updates observable.
- Important symbols: `foo.bar`, `sub`, repeated `utimes` and decrement.
- Integration role: likely validates writable `@var` or repeated statement-level lvalue capture/update behavior.
- Study note: multiple calls make cumulative state changes easy to assert.
