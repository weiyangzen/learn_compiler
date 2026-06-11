# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/stnt1w.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/stnt1w.s`
Purpose: positive coverage for non-temporal word stores.
Important symbols/configuration: uses `lsl #2` addressing and the standard MC/objdump/round-trip harness.
Dependencies/integration: complements `st1w.s` and `stnt1{b,h,d}.s` in the SME2 memory-op family.
Risks/study notes: the family-wide pattern makes this useful for studying how size is encoded in addressing syntax and opcode fields.
