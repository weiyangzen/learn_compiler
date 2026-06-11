# Research: sources/lttng-tools/tests/regression/ust/ust-dl/libbar-tp.c

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/ust-dl/libbar-tp.c`
Purpose: probe-definition TU for `libbar` tracepoints. It materializes `TRACEPOINT_CREATE_PROBES` for `libbar-tp.h`.
Study notes: integration is with the separate `libtp` provider library rather than `libbar` itself. Risk is limited to provider/header mismatch.
