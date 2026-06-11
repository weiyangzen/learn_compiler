# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/frinti-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frinti-diagnostics.s`
Purpose: negative validation for `frinti`. Important checks mirror `frinta-diagnostics.s`: invalid `.b`, `/z` requiring newer ISA, invalid restricted predicate. Integration role: keeps the assembler’s acceptance matrix aligned across rounding variants. Risks/study notes: diagnostic duplication is deliberate; divergence would be suspicious.
