# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfvqmacc-invalid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfvqmacc-invalid.s`
Purpose: Negative overlap coverage for SiFive int8 matrix multiply-accumulate families.
Important symbols/configuration: Uses `+v,+xsfvqmaccqoq,+xsfvqmaccdod`; checks `sf.vqmaccu`, `sf.vqmacc`, `sf.vqmaccus`, `sf.vqmaccsu` in both `2x8x2` and `4x8x4` shapes, with overlaps against `vs1` and `vs2`.
Dependencies/integration: Exercises operand validation independent of encoding correctness.
Risks/study notes: The shape suffix controls vector group sizing, so overlap rules are shape-sensitive; this file samples both.
