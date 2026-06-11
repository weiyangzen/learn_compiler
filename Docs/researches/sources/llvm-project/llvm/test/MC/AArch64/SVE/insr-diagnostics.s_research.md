# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/insr-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/insr-diagnostics.s`
Purpose: negative validation for `insr`, which inserts a scalar into a vector lane and shifts. Important checks reject mismatched scalar register classes (`w/x` and SIMD scalar `b/h/s/d` must match vector element width), and forbid predicated MOVPRFX beforehand. Integration role: captures the operand-typing matrix for a mixed vector-scalar instruction. Risks/study notes: the file shows both GPR and SIMD-scalar forms are accepted, but only with matching width.
