# Research: sources/systemtap/testsuite/systemtap.base/at_var_cu_1.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/at_var_cu_1.c`
- Main compilation unit for cross-CU static-variable tests.
- Important symbols: extern calls to `foo/bar/baz/bah`, local static `main_global`, and `main` invoking helpers.
- Integration role: pairs with other CUs to test how SystemTap resolves same-named statics and CU-scoped variables.
- Study note: `main_global` is present but unused in C, suggesting it exists purely for debug info.
