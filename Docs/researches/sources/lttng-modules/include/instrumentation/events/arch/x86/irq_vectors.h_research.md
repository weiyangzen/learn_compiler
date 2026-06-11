# Research: sources/lttng-modules/include/instrumentation/events/arch/x86/irq_vectors.h

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/lttng-modules/include/instrumentation/events/arch/x86/irq_vectors.h`
- Purpose: defines paired entry/exit tracepoints for common x86 interrupt vectors.
- Key symbols/config: `x86_irq_vectors_vector_class`, macro `LTTNG_IRQ_VECTOR_TRACEPOINT_EVENT_INSTANCE_MAP`, instances for local timer, reschedule, spurious/error APIC, IPIs, thermal, etc.
- Dependencies/integration: pure tracepoint-definition layer using LTTng macros.
- Risks/study notes: event coverage is fixed and manual; adding/removing vector types requires source edits rather than generated tables.
