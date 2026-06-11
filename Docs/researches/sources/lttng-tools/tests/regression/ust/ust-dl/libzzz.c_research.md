# Research: sources/lttng-tools/tests/regression/ust/ust-dl/libzzz.c

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/ust-dl/libzzz.c`
Purpose: exports `zzz()` and emits `libzzz:zzz` using dynamic-linkage probes. It is the bottom dependency in the load/unload chain.
Study notes: the file mirrors `libbar.c`/`libfoo.c` structurally. Risk is only around tracepoint provider ownership/linkage.
