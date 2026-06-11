# Research: sources/lttng-tools/tests/regression/ust/exit-fast/Makefile.am

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/exit-fast/Makefile.am`
- Purpose: builds the fast-exit test program and packages the Python validator.
- Important symbols/configuration: `exit-fast` links against `UST_LIBS`; warnings are relaxed for tracepoint headers.
- Dependencies/integration: standard small C fixture + Python test arrangement.
- Risks/study notes: nothing unusual beyond the runtime scenario being crash/kill-sensitive.
