# Research: sources/lttng-tools/src/bin/lttng-consumerd/Makefile.am

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/src/bin/lttng-consumerd/Makefile.am`
Purpose: defines the `lttng-consumerd` program build. Symbols/config: `lttnglibexec_PROGRAMS`, source list, `LDADD`, `LDFLAGS=-rdynamic`, optional `UST_CTL_LIBS`, `UST_CFLAGS`, `DL_LIBS`. Depends on many internal common libraries and optional UST control support/instrumentation. Integration role: links the consumer daemon against buffering, health, scheduling, tracepoint, and atomic support. Risks/study notes: instrumentation changes both link and compile flags; `-rdynamic` expands exported symbol surface.
