# Research: sources/systemtap/testsuite/systemtap.context/uprobe_stmt_num.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.context/uprobe_stmt_num.c`
- Purpose/integration: userspace statement-number fixture; `func()` has a few simple intermediate variables and calls `func2()`, and `main` passes its result to `srand` to force evaluation.
- Key points/risks/study: dependencies are minimal libc; the useful part is the sequence of source statements inside `func`, not the runtime result.
