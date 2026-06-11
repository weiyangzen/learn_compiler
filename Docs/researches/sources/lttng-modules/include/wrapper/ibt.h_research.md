# Research: sources/lttng-modules/include/wrapper/ibt.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/ibt.h`
x86-only helper for temporarily disabling CET indirect-branch tracking around indirect calls that may need it. It saves/restores interrupt state and the `MSR_IA32_S_CET` IBT bit.
Important symbols are `wrapper_irq_ibt_save` and `wrapper_irq_ibt_restore`, with no-op fallbacks when `CONFIG_X86_KERNEL_IBT` is absent. Risks are architecture specificity and the need to avoid CPU migration while the MSR is altered.
