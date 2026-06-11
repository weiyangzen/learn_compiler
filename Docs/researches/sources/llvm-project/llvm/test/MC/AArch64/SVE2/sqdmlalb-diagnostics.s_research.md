# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlalb-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlalb-diagnostics.s`
Negative test for saturating doubling multiply-accumulate long bottom-half forms, covering invalid indexed registers, lane bounds, illegal widening widths, and predicated `movprfx` hazards. It is the saturating/doubling analogue of `smlalb-diagnostics.s`, so it is useful for comparing semantic families sharing operand rules.
