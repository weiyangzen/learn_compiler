# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cnot.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cnot.s`
Positive test for `cnot` over `.b/.h/.s/.d`, plus explicit MOVPRFX compatibility cases that are allowed. Dependencies are the normal MC/disassembler harness; study `cnt.s` and `fabs.s` nearby because they share the same unary predicated vector shape.
