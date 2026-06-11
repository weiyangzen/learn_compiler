# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/frinti.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frinti.s`
Purpose: positive encode/decode and MOVPRFX tests for `frinti`. Important symbols: `.h/.s/.d` predicated forms with exact opcode bytes. Integration role: regression guard for round-to-integer variant selection. Risks/study notes: printer text is nearly identical across files, so byte checks carry most of the discriminating value.
