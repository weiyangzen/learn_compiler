# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmla.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmla.s`
Purpose: positive coverage for `fnmla` encoding/printing and MOVPRFX interaction. Important symbols: `.h/.s/.d` predicated forms, feature-gating checks, and unknown decode expectations. Integration role: regression guard for one FMA-family opcode variant. Risks/study notes: compare only the opcode bytes against `fnmad/fnmls/fnmsb`; operand structure is otherwise identical.
