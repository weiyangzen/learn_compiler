# Research: sources/systemtap/runtime/stp_helper_lock.h

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/stp_helper_lock.h`
Compatibility layer that abstracts regular spin/rw locks versus raw locks for PREEMPT_RT kernels, plus NMI-safe spinlock wrappers. Important symbols are `stp_nmi_spin_lock_irqsave`, `stp_nmi_spin_unlock_irqrestore`, `stp_spinlock_t`, `stp_rwlock_t`, `STP_DEFINE_*LOCK`, and `STAP_SPIN_TRYLOCK_MAX_COUNT`. Integration role is providing one lock API the rest of runtime code can use across RT and non-RT kernels; risks are bounded busy-spin behavior in NMI context and semantics differences when rwlocks collapse to raw spinlocks on RT.
