# Research: sources/perfetto/protos/perfetto/trace/generic_kernel/generic_power.proto

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/generic_kernel/generic_power.proto`
Generic-kernel CPU frequency schema. `GenericKernelCpuFrequencyEvent` standardizes CPU id plus frequency in Hz. Its role is a kernel-agnostic replacement for ftrace-specific `CpuFrequencyFtraceEvent`; consumers need to handle different units (`Hz` here vs platform-specific elsewhere).
