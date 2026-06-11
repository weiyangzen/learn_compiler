# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/partial-reg-update-2.s

Source group: `group-007159-a0ed379c11df`
Grouped report: `Docs/researches/groups/group-007159-a0ed379c11df_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/partial-reg-update-2.s`
This file checks a partial-register dependency chain on Znver2: `imulq %rax,%rbx`, then 16-bit `lzcntw %ax,%bx`, then 32-bit `addl %ecx,%ebx`. The assertions verify that `llvm-mca` serializes the chain into 9 cycles and 4 uOps, with the `lzcntw` and `addl` waiting behind the earlier producer despite their nominal 1-cycle latencies. It depends on `-timeline` output only; risk is that false-dependency rules for mixed-width register writes are subtle and easy to regress in the scheduler model.
