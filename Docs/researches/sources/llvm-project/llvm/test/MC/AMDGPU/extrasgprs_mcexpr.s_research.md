# Research: sources/llvm-project/llvm/test/MC/AMDGPU/extrasgprs_mcexpr.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/extrasgprs_mcexpr.s`
Purpose: verifies the target-dependent MC expression function `extrasgprs(...)`. Important symbols are `.set extrasgpr_none/vcc/flatscr/xnack` and per-GPU expected integer results, including `gfx942` where architected flat scratch makes all cases collapse to 6. Dependencies are target feature queries inside the expression evaluator and plain text assembly output. Integration role: this is a lightweight contract for compile-time resource accounting exposed to assembly authors. Risks/study notes: unlike most files here, no encoding is checked; the value of interest is the assembler-time folded constant.
