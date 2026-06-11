# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvvfmm-invalid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvvfmm-invalid.s`
Purpose: Negative operand validation for floating-point matrix multiply-accumulate instructions.
Important symbols/configuration: Uses `+experimental-zvvfmm`; checks that `vfmmacc.vv` rejects masks, widening/scaled forms require `v0.scale`, only `v0.scale` is accepted, and `vd/vs1/vs2` cannot overlap `v0.scale`. Also checks too-few-operands for implicit-scale forms `vfwimmacc/vfqimmacc/vf8wimmacc`.
Dependencies/integration: Validates custom operand kinds and reserved mask semantics in the assembler.
Risks/study notes: The `.scale` operand is the central concept. This file is the best reference for how LLVM models scale-controlled matrix ops as distinct from ordinary masked vector instructions.
