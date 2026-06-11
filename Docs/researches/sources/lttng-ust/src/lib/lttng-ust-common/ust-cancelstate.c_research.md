# Research: sources/lttng-ust/src/lib/lttng-ust-common/ust-cancelstate.c

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-common/ust-cancelstate.c`
Implements per-thread nested cancellation suppression around critical sections. `lttng_ust_cancelstate_disable_push/pop()` preserve the outermost prior cancellation state; misuse or imbalance returns `-1` and logs errors.
