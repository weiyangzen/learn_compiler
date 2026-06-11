# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/partial-reg-update.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/partial-reg-update.s`
Classic partial-register stall sequence: `imulw %ax,%cx`, `addb %al,%cl`, then `addl %ecx,%ebx`, where the 32-bit consumer must wait on the byte update. This is the simplest study entry for Barcelona’s partial-register merge behavior.
