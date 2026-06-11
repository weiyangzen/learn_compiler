# Research: sources/systemtap/testsuite/systemtap.base/at_var_cu_2.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/at_var_cu_2.c`
- Second CU with its own file-local static `counter`, modified by `foo` and `bar`.
- Integration role: distinguishes one static `counter` instance from the one in `at_var_cu_3.c`.
- Risk/study note: same symbol name across CUs is the point of the test.
