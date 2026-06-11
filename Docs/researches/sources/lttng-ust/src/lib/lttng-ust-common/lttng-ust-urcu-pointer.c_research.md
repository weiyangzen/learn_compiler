# Research: sources/lttng-ust/src/lib/lttng-ust-common/lttng-ust-urcu-pointer.c

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-common/lttng-ust-urcu-pointer.c`
Exports wrapper symbols for pointer RCU operations to non-LGPL-compatible code while keeping the real implementation in static/internal URCU headers. Symbols like `lttng_ust_rcu_set_pointer_sym` and `lttng_ust_rcu_cmpxchg_pointer_sym` add write barriers before atomic ops, so this file is small but ABI-relevant.
