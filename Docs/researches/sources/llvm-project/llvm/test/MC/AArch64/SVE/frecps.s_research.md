# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/frecps.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frecps.s`
Purpose: positive encode/decode tests for `frecps` on `.h/.s/.d`. Important symbols: three binary vector forms and standard feature/unknown-disassembly checks. Integration role: regression guard for reciprocal-step opcode selection and printing. Risks/study notes: absence of MOVPRFX-positive cases is intentional and should not be “filled in.”
