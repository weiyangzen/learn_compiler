# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/frsqrts.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frsqrts.s`
Purpose: positive encode/decode tests for `frsqrts` across `.h/.s/.d`. Important configuration: shared harness; no MOVPRFX compatibility because the diagnostic file marks it unpredictable. Integration role: preserves opcode bytes and printer output. Risks/study notes: another estimate-step counterpart to `frecps`.
