# Research: sources/lttng-modules/src/probes/lttng-probe-kvm-x86.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-kvm-x86.c`
x86-specific KVM probe module. It includes `kvm_emulate.h` on newer kernels/RHEL ranges, plus `trace/events/kvm.h`, and emits arch-specific instrumentation.

Dependencies and integration:
Shares the same KVM/x86/private-header constraints as the MMU variant.

Risks/study notes:
Kernel-version matrix is the main complexity; runtime logic remains generated.
