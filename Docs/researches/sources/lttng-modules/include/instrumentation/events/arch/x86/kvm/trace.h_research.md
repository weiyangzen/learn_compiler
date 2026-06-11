# Research: sources/lttng-modules/include/instrumentation/events/arch/x86/kvm/trace.h

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/lttng-modules/include/instrumentation/events/arch/x86/kvm/trace.h`
- Purpose: broad x86 KVM tracepoint map for VM entry/exit, hypercalls, APIC/PIO/MSR/CR access, nested virtualization, emulation, and clock/TSC tracking.
- Key symbols/config: many `LTTNG_TRACEPOINT_EVENT_MAP` definitions plus version-gated `kvm_exit` and `kvm_emulate_insn`; helper macros `kei_decode_mode`, `trace_kvm_*` aliases.
- Dependencies/integration: tightly coupled to KVM internals, architecture headers, wrapper shims, and kernel version compatibility macros.
- Risks/study notes: dense version branching changes both prototypes and field extraction logic; several accesses flip between pointer and value forms of `kvm_x86_ops`, which is exactly the kind of kernel API churn this layer is absorbing.
