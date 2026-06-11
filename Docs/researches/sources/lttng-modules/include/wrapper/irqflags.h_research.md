# Research: sources/lttng-modules/include/wrapper/irqflags.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/irqflags.h`
Architecture-sensitive helper for determining whether interrupts were disabled in a saved register frame. It only has a real implementation on x86 and returns `-1` on other architectures.
Important symbol is `lttng_regs_irqs_disabled`. Integration role is likely probe-context classification; risk is that non-x86 callers only get “unknown,” so code must tolerate tri-state behavior.
