# Research: sources/lttng-modules/include/instrumentation/events/irq.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/irq.h`
- Purpose: Defines hardirq and softirq entry/exit/raise tracepoints.
- Important symbols/configuration: `irq_handler_entry/exit` plus enum `irq_softirq_names` and reusable class `irq_softirq` mapped to `softirq_entry`, `softirq_exit`, and `softirq_raise`.
- Dependencies/integration: Uses `struct irqaction` names and kernel softirq constants; includes a `static_assert` under `LTTNG_TRACEPOINT_ENUM_GENERATE` to keep enum coverage aligned with `NR_SOFTIRQS`.
- Risks/study notes: Good file for understanding LTTng enum support; compatibility risk is limited to softirq constant changes such as `IRQ_POLL_SOFTIRQ` vs `BLOCK_IOPOLL_SOFTIRQ`.
