# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/fscale.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/fscale.s`
Purpose: positive encoding/disassembly test for SME2 FP8 `fscale` on 2-vector and 4-vector SVE list groups. Important forms cover `.h/.s/.d` lists combined with either a single vector element source or another list. Dependencies/integration: `llvm-mc`, `llvm-objdump`, `+sme2,+fp8`. Risks/study notes: like other SME2 list instructions, valid starting vector alignment is a core constraint.
