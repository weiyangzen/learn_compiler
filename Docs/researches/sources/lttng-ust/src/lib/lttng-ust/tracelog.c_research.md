# Research: sources/lttng-ust/src/lib/lttng-ust/tracelog.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/tracelog.c`
Purpose: generates per-loglevel `tracelog` entrypoints through a macro template. Important symbols: `LTTNG_UST_TRACELOG_CB(level)` and the emitted `lttng_ust__tracelog_*` / `lttng_ust__vtracelog_*` functions for all UST log levels; deps: same as `tracef.c` plus tracelog provider header. Integration role: bridges logging-style APIs to tracepoints with explicit file/line/function metadata; risk/study note: code generation via macro expansion hides the concrete symbol set, so this file is best read alongside the provider header and public declarations.
