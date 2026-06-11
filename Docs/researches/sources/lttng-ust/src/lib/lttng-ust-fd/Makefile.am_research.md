# Research: sources/lttng-ust/src/lib/lttng-ust-fd/Makefile.am

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-fd/Makefile.am`
Builds `liblttng-ust-fd.la`, the libc close/fclose/close_range interposition layer, linked against both `liblttng-ust` and `liblttng-ust-common`. This separation makes fd protection optional/deployable as its own preloadable library.
