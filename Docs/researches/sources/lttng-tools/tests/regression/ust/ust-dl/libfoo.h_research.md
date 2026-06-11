# Research: sources/lttng-tools/tests/regression/ust/ust-dl/libfoo.h

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/ust-dl/libfoo.h`
Purpose: export header for `foo()`. It is part of the ABI surface used by `prog.c` through `dlsym`.
Study notes: only symbol is `LTTNG_EXPORT int foo(void);`. Risk is low but renaming breaks the test’s explicit `dlsym("foo")`.
