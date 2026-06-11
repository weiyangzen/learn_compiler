# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/cvt.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/cvt.s`
Purpose: positive encoding/disassembly test for SME2 FP8 convert instructions on SVE vector lists. Important coverage spans list-to-list expands (`f1cvt`, `bf1cvt`, `bf2cvt`, `f2cvt` and `...l` forms) and list-to-vector packing (`fcvt`, `fcvtn`, `bfcvt`). Dependencies/integration: `llvm-mc`, `llvm-objdump`, `+sme2,+fp8`. Risks/study notes: the instruction family is list-oriented rather than lane-oriented; operand grouping is the central concept.
