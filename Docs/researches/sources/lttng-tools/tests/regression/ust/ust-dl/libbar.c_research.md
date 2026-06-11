# Research: sources/lttng-tools/tests/regression/ust/ust-dl/libbar.c

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/ust-dl/libbar.c`
Purpose: exports `bar()` and emits `tracepoint(libbar, bar)` using dynamic-linkage probe mode. This is a leaf in the test library chain aside from its dependency on `libzzz`.
Study notes: key defines are `TRACEPOINT_DEFINE` and `TRACEPOINT_PROBE_DYNAMIC_LINKAGE`; function `bar()` returns `1` after emitting. Risk is linkage/model specific: moving probe mode or provider ownership would alter the dl test.
