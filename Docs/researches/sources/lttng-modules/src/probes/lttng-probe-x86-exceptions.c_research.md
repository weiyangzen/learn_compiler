# Research: sources/lttng-modules/src/probes/lttng-probe-x86-exceptions.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-x86-exceptions.c`
x86 exceptions tracepoint probe wrapper.

Dependencies and integration:
Built only on `CONFIG_X86` when `arch/x86/include/asm/trace/exceptions.h` exists. Uses arch-specific instrumentation path `instrumentation/events/arch/x86/exceptions.h`.

Risks/study notes:
Arch-scoped tracepoint names and include paths differ from generic subsystem probes.
