# Research: sources/lttng-modules/include/instrumentation/events/arch/x86/kvm/mmutrace.h

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/lttng-modules/include/instrumentation/events/arch/x86/kvm/mmutrace.h`
- Purpose: KVM MMU tracepoint compatibility layer covering many kernel-version-specific event signatures and field layouts.
- Key symbols/config: `LTTNG_KVM_MMU_PAGE_FIELDS`, events like `kvm_mmu_pagetable_walk`, `kvm_mmu_get_page`, `mark_mmio_spte`, `handle_mmio_page_fault`, `fast_page_fault`; extensive `#if` branches for Linux/RHEL ranges.
- Dependencies/integration: depends on KVM internal structs/types/helpers and LTTng compatibility version macros.
- Risks/study notes: this file is ABI-fragile by design; correctness depends on matching exact upstream kernel signature drift. Study the preprocessor branches first before reasoning about any single event.
