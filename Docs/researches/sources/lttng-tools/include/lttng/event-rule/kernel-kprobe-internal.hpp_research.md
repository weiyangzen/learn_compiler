# Research: sources/lttng-tools/include/lttng/event-rule/kernel-kprobe-internal.hpp

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-rule/kernel-kprobe-internal.hpp`
Purpose: internal storage and payload format for kernel kprobe/kretprobe event rules. Important symbols: internal instrumentation-site enum distinguishing single-location vs entry/exit instrumentation, rule struct with event `name` and `lttng_kernel_probe_location *`, comm struct, creation helper, internal site setter/getter. Dependencies: payload-view, event-rule internals, public kprobe header. Integration role: adapts the generic rule framework to both `LTTNG_EVENT_PROBE` and `LTTNG_EVENT_FUNCTION` style kernel instrumentation. Risks/study notes: instrumentation-site is internal-only here but materially affects semantics; mismatches between site and generated event type would be a subtle bug.
