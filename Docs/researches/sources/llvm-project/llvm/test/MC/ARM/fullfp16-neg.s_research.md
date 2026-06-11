# Research: sources/llvm-project/llvm/test/MC/ARM/fullfp16-neg.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/fullfp16-neg.s`
Purpose: comprehensive negative coverage for scalar FullFP16 instructions when `-fullfp16` or related register support is absent. Important configuration is `armv8a-none-eabi` with `-mattr=-fullfp16` in ARM and Thumb; symbols cover arithmetic, comparison, conversions, rounding, fused ops, FP16 loads/stores/moves. Integration role is feature gating for scalar FP16 plus separate gating for “16-bit fp registers”; risk is diagnostic overlap because some failures are feature-based and some are register-class-based.
