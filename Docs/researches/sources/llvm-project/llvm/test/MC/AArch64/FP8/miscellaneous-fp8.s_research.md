# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8/miscellaneous-fp8.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/miscellaneous-fp8.s`
Purpose: positive encoding/disassembly matrix for a broad FP8 instruction set beyond dot/FMA. Important coverage includes BF1/BF2/F1/F2 widen-converts, `fcvtn`/`fcvtn2` packing to FP8, and vector `fscale` across half/single/double widths. Dependencies/integration: `llvm-mc`, `llvm-objdump`, `+fp8`. Risks/study notes: this is the main positive reference for “miscellaneous” FP8 opcodes.
