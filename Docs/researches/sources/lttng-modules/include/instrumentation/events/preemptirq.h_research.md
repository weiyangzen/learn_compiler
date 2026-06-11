# Research: sources/lttng-modules/include/instrumentation/events/preemptirq.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/preemptirq.h`
- Purpose: Conditional tracing of IRQ/preemption enable-disable toggles.
- Important symbols/configuration: Entire file only exists under `CONFIG_PREEMPTIRQ_EVENTS`; class `preemptirq_template` maps to `preemptirq_irq_*` and/or `preemptirq_preempt_*` depending on kernel config/version-derived `LTTNG_TRACE_IRQ` and `LTTNG_TRACE_PREEMPT`.
- Dependencies/integration: Uses kernel tracing config semantics rather than subsystem data structures; payload is just caller and parent IPs.
- Risks/study notes: Source presence does not guarantee event availability. The important study point is config gating logic, especially the 4.19-era shift to `CONFIG_TRACE_IRQFLAGS` and `CONFIG_TRACE_PREEMPT_TOGGLE`.
