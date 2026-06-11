# Research: sources/lttng-tools/tests/regression/ust/ust-dl/libfoo.c

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/ust-dl/libfoo.c`
Purpose: exports `foo()`, emits `libfoo:foo`, then calls `bar()`. This makes `libfoo` the top of the dependency chain `foo -> bar -> zzz`.
Study notes: important integration is both direct event emission and indirect library dependency traversal. Risk is that changing the call graph changes expected library load behavior in the test.
