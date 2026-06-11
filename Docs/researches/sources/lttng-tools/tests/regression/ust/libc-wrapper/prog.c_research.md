# Research: sources/lttng-tools/tests/regression/ust/libc-wrapper/prog.c

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/libc-wrapper/prog.c`
- Purpose: allocation-heavy fixture program for the libc wrapper.
- Important symbols: `N_ITER = 1000`; allocates varying sizes, copies a static string, frees half immediately and the rest later.
- Dependencies/integration: linked against the wrapper library so `malloc`/`free` generate tracepoints.
- Risks/study notes: no direct tracepoint calls appear here; all tracing is via interposition.
