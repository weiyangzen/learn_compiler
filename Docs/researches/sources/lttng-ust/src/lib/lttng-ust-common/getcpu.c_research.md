# Research: sources/lttng-ust/src/lib/lttng-ust-common/getcpu.c

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-common/getcpu.c`
Provides a replaceable `lttng_ust_get_cpu_sym` callback and loads an optional getcpu plugin from `LTTNG_UST_GETCPU_PLUGIN`. The ABI contract mirrors the clock plugin model: a shared object must export `lttng_ust_getcpu_plugin_init()` and call `lttng_ust_getcpu_override()` to publish a callback.
