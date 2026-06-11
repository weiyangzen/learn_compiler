# Research: sources/lttng-modules/include/instrumentation/events/kvm.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/kvm.h`
- Purpose: Provides KVM tracepoints for userspace exits, IRQ routing, MMIO, FPU state changes, page aging, and async page fault flow.
- Important symbols/configuration: `kvm_mmio` has a major ABI split between raw `u64 val` and variable-length `void *val`; several events are conditional on `__KVM_HAVE_IOAPIC` or `CONFIG_KVM_ASYNC_PF`.
- Dependencies/integration: Pulls directly from KVM structs like `kvm_memory_slot` and kernel networking/arch-style integer types; event naming matches upstream KVM tracepoints via `TRACE_SYSTEM kvm`.
- Risks/study notes: MMIO event format changes are the main consumer-facing hazard; readers must know whether a trace contains inline bytes or a scalar value based on kernel branch.
