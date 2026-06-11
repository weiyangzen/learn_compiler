# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/lasta.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lasta.s`
Purpose: positive encode/decode tests for `lasta` into `w/x` and `b/h/s/d` destinations. Important symbols: separate encodings for GPR vs SIMD-scalar destinations and standard feature gating. Integration role: preserves assembler/disassembler behavior for last-active extraction. Risks/study notes: useful contrast with `lastb.s`, where only the chosen active element changes, not the general operand structure.
