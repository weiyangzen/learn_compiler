# Research: sources/lttng-modules/src/probes/lttng-probe-x86-irq-vectors.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-x86-irq-vectors.c`
x86 IRQ vectors tracepoint probe wrapper.

Dependencies and integration:
Built only on `CONFIG_X86` when the kernel exports `asm/trace/irq_vectors.h`. Uses LTTng arch/x86 instrumentation.

Risks/study notes:
Same arch-specific pattern as exceptions.
