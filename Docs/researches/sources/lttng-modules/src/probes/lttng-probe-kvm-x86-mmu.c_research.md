# Research: sources/lttng-modules/src/probes/lttng-probe-kvm-x86-mmu.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-kvm-x86-mmu.c`
x86 KVM MMU probe module. It includes KVM private MMU tracing internals with substantial version gating and then instantiates LTTng equivalents from `instrumentation/events/arch/x86/kvm/mmutrace.h`.

Dependencies and integration:
Requires `CONFIG_KVM`, `CONFIG_X86`, `CONFIG_KALLSYMS_ALL`, and multiple private KVM headers. Uses different internal headers for kernels before/after 5.9/5.10 and certain RHEL ranges.

Risks/study notes:
One of the most kernel-internal probes. Small upstream header changes can break it. The custom include path setup in `Kbuild` is essential.
