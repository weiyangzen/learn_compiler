# Research: sources/systemtap/testsuite/systemtap.base/ustack_3.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.base/ustack_3.c`
- Purpose/integration: deep-recursion/backtrace stress target; `my_func_name_is_very_long...` recurses to depth 200 and hits `mark()` at the base case.
- Key points/risks/study: the intentionally long function name stresses symbol formatting/truncation, and the recursion depth stresses stack walking; no external dependencies.
