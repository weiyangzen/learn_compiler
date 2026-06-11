# Research: sources/lttng-ust/src/lib/lttng-ust-common/clock.c

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-common/clock.c`
Implements trace clock override plumbing around global `lttng_ust_trace_clock`, with default monotonic callbacks and opt-in plugin loading via `LTTNG_UST_CLOCK_PLUGIN`. Important symbols are the `*_set_*_cb`, `*_get_*_cb`, `lttng_ust_enable_trace_clock_override()`, and `lttng_ust_clock_init()` entry points; ordering relies on URCU/CMM barriers before publishing `user_tc`. Risks: override becomes immutable once published (`-EBUSY`), plugin init must export `lttng_ust_clock_plugin_init`, and default UUID reads `/proc/sys/kernel/random/boot_id`, making Linux `/proc` availability part of behavior.
