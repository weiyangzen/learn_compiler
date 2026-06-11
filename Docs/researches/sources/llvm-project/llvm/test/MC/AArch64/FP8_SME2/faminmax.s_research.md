# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/faminmax.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/faminmax.s`
Purpose: positive encoding/disassembly test for SME2 list-based `famax`/`famin`. Important coverage spans `.h`, `.s`, and `.d` list pairs and quads, with feature gating on `faminmax sme2`. Dependencies/integration: `llvm-mc`, `llvm-objdump`. Risks/study notes: compare 2-vector vs 4-vector encodings; list arity changes opcode fields.
