# Research: sources/lttng-modules/include/lttng/tracer-core.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/lttng/tracer-core.h`
Minimal core tracer configuration header. Its main visible job is deciding whether ring-buffer payloads should preserve natural alignment (`RING_BUFFER_ALIGN`) based on kernel config.
Dependencies are `linux/list.h`, `linux/percpu.h`, and `ringbuffer/config.h`. Integration role is foundational: many later alignment decisions in ring-buffer and event code depend on whether `RING_BUFFER_ALIGN` is defined.
