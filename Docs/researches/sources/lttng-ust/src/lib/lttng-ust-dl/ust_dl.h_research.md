# Research: sources/lttng-ust/src/lib/lttng-ust-dl/ust_dl.h

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-dl/ust_dl.h`
Tracepoint schema for DSO lifecycle events: `dlopen`, optional `dlmopen`, `build_id`, `debug_link`, and `dlclose`. Payloads are ABI-relevant because they encode base address, path, flags, ELF memory size, build-id bytes, and debug-link metadata.
