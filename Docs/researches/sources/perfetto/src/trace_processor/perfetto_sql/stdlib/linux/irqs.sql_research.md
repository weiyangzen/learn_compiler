# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/irqs.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/irqs.sql`
Purpose: normalize hard IRQs, soft IRQs, all IRQs, and interrupt mapping metadata.

Important symbols/configuration: `linux_hard_irqs` filters `track.type = 'cpu_irq'`; `linux_soft_irqs` filters `cpu_softirq`; `linux_irqs` unions them with `is_soft_irq` and null parent for soft IRQs; `linux_interrupt_mapping` exposes `_linux_interrupt_mapping`.

Dependencies: `slices`/`track`, and an intrinsic/internal `_linux_interrupt_mapping`.

Integration role: makes IRQ activity accessible as ordinary slice-like views.

Risks/study notes: `linux_interrupt_mapping` depends on a backing object not defined here; soft IRQs lose parent/preemption structure by design.
