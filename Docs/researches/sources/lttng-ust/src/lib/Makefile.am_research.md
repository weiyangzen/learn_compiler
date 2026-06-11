# Research: sources/lttng-ust/src/lib/Makefile.am

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/Makefile.am`
Top-level Automake dispatcher for `src/lib`; it builds the core libraries first and conditionally adds plugin/agent subdirs behind `ENABLE_*` feature flags. It also installs `lttng-ust.pc` and `lttng-ust-ctl.pc`, so this file is the packaging/build entry point that controls which ABI surfaces exist in a given build.
