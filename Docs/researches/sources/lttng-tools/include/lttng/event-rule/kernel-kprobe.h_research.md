# Research: sources/lttng-tools/include/lttng/event-rule/kernel-kprobe.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-rule/kernel-kprobe.h`
Purpose: public API for kernel kprobe event rules. Important symbols: constructor from `lttng_kernel_probe_location`, location getter, event-name get/set. Dependencies: base event-rule API and kernel-probe-location API. Integration role: user-facing abstraction for kernel probe instrumentation; initial event name is derived from the probe location but can be overridden. Risks/study notes: create-time name synthesis differs by location kind (symbol+offset vs address); callers should not rely on synthesized names for stable identity if they later override them.
