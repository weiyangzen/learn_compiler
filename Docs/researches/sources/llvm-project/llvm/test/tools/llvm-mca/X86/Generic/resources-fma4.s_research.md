# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-fma4.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-fma4.s`
Purpose: analogous coverage for deprecated/AMD FMA4 four-operand instructions, including cases where either of two inputs is memory. Important expectation: register forms are `1 uOp / 5 cyc / 0.50 RT`, while either memory-source position costs `2 uOps / 10 cyc / 0.50 RT`; unlike FMA3, this file also guards correct printing of the extra source operand. Integration role: keeps llvm-mca’s legacy FMA4 scheduling aligned with the generic model and ensures both memory-operand positions are accepted equivalently. Risk: because FMA4 is niche, regressions could come from assembler/disassembler handling as much as from scheduler data.
