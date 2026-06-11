# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/partial-reg-update.s

Source group: `group-007159-a0ed379c11df`
Grouped report: `Docs/researches/groups/group-007159-a0ed379c11df_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/partial-reg-update.s`
Baseline partial-register update test: 16-bit `imulw %ax,%cx`, then 8-bit `addb %al,%cl`, then 32-bit `addl %ecx,%ebx`. The expected 8-cycle serialized timeline shows that the byte write to `%cl` still constrains the later full `%ecx` consumer in LLVM’s Znver2 model. This is a compact dependency test with no resource-pressure checks; risk is that exact wait counts can shift if partial-register handling or retire modeling changes.
