# Research: sources/lttng-ust/src/lib/lttng-ust-fork/Makefile.am

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-fork/Makefile.am`
Builds `liblttng-ust-fork.la`, the process-control interposition layer, with `UST_COMPONENT=liblttng-ust-fork`. This DSO exists to keep tracer state coherent across fork/clone/credential-namespace transitions.
