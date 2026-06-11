# Research: sources/llvm-project/llvm/test/MC/X86/apx/andn-att.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/andn-att.s`
- Purpose: AT&T encoding test for APX forms of BMI1 `andn`.
- Important details: covers `{nf}` and `{evex}` on classic-width registers plus undecorated APX extended-register cases; includes register and memory inputs, 32/64-bit variants, and i386 rejection with `ERROR-COUNT-12`.
- Integration/risk/study notes: this validates APX decoration support layered onto a BMI instruction with inherent 3-operand semantics; the study point is that extended-register APX forms use undecorated syntax while legacy-width cases explicitly test decorator bits.
