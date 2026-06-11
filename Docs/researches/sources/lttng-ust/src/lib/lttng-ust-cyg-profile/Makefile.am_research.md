# Research: sources/lttng-ust/src/lib/lttng-ust-cyg-profile/Makefile.am

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-cyg-profile/Makefile.am`
Builds two instrumentation helper DSOs, `liblttng-ust-cyg-profile` and `-fast`, both linked against `liblttng-ust`. The distinction is source-level and reflected in separate test/run scripts, implying two tracing granularity/perf tradeoffs.
