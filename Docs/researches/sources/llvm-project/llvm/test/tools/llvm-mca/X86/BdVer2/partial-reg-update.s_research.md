# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/partial-reg-update.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/partial-reg-update.s`
Purpose: classic mixed-width register merge case: `imulw %ax,%cx`, `addb %al,%cl`, `addl %ecx,%ebx`. The checks show a strictly serial timeline even though each later op is nominally cheap, because the register state must be reconciled across 16/8/32-bit views. Integration role is foundational partial-register regression coverage; study note: this is the simplest file for understanding why low/high-width writes poison later full-register consumers.
