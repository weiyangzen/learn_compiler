# Research: sources/lttng-tools/include/lttng/event-rule/kernel-uprobe-internal.hpp

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-rule/kernel-uprobe-internal.hpp`
Purpose: internal representation and payload format for kernel uprobe event rules. Important symbols: rule struct with event `name` and `lttng_userspace_probe_location *`, comm struct, payload constructor, mutable-location accessor. Dependencies: payload-view, event-rule internals, public uprobe header. Integration role: generic-rule specialization for Linux user-space probe instrumentation via the kernel tracer. Risks/study notes: mutable accessor is internal-only and suggests in-place adjustment during translation/serialization; ownership of complex location objects is central.
