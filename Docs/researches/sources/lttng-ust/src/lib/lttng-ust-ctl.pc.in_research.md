# Research: sources/lttng-ust/src/lib/lttng-ust-ctl.pc.in

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-ctl.pc.in`
Pkg-config template for the public control library. Consumers linking against `lttng-ust-ctl` also get `-llttng-ust-common`; no additional `Requires:` are exported, so transitive ABI exposure is kept in `Libs:`.
