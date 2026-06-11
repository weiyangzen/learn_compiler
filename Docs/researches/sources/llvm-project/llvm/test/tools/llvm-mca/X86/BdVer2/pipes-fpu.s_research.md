# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/pipes-fpu.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/pipes-fpu.s`
Purpose: broad BdVer2 FPU/vector pipeline map using representative ops for VALU, integer-vector multiply, convert, carryless multiply, add, and sqrt in XMM/YMM forms. Important symbols are `vpclmulqdq` as a 6-uop heavy hitter and the contrasting `vaddps`/`vsqrtps` pressure on FMA/FPU resources. Integration role is resource-class assignment regression; risk is high because the file asserts exact fractional pressure across many named resources.
