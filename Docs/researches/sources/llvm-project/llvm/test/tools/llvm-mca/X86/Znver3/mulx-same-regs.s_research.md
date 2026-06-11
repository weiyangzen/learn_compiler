# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/mulx-same-regs.s

Source group: `group-007163-018431068e97`
Grouped report: `Docs/researches/groups/group-007163-018431068e97_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/mulx-same-regs.s`
- Purpose: regression for PR51495 covering `mulx*` when both architectural destinations are the same register.
- Important symbols/configuration: `mulxl %eax, %eax, %eax` and `mulxq %rax, %rax, %rax`, each analyzed over two iterations.
- Dependencies: `llvm-mca` operand-alias semantics for BMI2 `mulx` and Znver3 scheduling tables.
- Integration role: locks in the architectural rule noted in the comment: if both destinations match, the surviving value is the high half, which affects recurrence behavior.
- Risks: operand-alias lowering can easily mis-handle this as either the low-result case or as two independent writes; either mistake would change the loop timing.
- Study notes: despite the nominal 4-cycle latency, this variant takes 11 cycles for two iterations rather than 10, which is the distinguishing signature from `mulx-lo-reg-use.s`.
