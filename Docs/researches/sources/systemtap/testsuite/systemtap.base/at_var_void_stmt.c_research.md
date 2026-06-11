# Research: sources/systemtap/testsuite/systemtap.base/at_var_void_stmt.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/at_var_void_stmt.c`
- Variant of `at_var` using an array field `foo.bar[0]` instead of a scalar.
- Integration role: tests statement-level variable access where the lvalue is array-indexed.
- Study note: same `utimes` side-effect pattern and optimization barrier as related fixtures.
