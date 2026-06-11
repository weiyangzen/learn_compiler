# Research: sources/lttng-ust/src/lib/lttng-ust-common/ust-common.c

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-common/ust-common.c`
Defines `lttng_ust_common_ctor()` as the shared initialization sequence for fd tracking, clock plugin setup, and getcpu plugin setup, plus `lttng_ust_common_alloc_tls()`. Its main role is constructor-order hardening: dependent libraries are expected to call it explicitly because cross-DSO constructor order is not reliable.
