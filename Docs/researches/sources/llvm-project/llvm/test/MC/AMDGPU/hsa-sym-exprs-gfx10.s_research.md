# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-sym-exprs-gfx10.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-sym-exprs-gfx10.s`
- Purpose: positive symbolic-expression test for gfx10 HSA descriptors, checking asm-to-asm preservation and asm-to-obj resolution.
- Important symbols/config: two kernels `expr_defined_later` and `expr_defined`; `.set defined_value/defined_2_bits/defined_boolean`; many directives use symbolic formulas.
- Dependencies: expression folding, descriptor fixups, asm printer, and object encoder.
- Integration role: shows which gfx10 fields can remain symbolic in emitted asm and how they collapse to defaults or concrete values once definitions are known.
- Risks/study notes: huge printed expressions expose internal bitfield recomposition formulas, so refactors in printer/evaluator can change these tests even without ABI changes.
