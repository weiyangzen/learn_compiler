# Research: sources/llvm-project/llvm/test/MC/ARM/idiv-2op.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/idiv-2op.s`
Purpose: validates two-operand aliases for `sdiv`/`udiv`, which should expand to `dst=lhs`. Important configuration spans Cortex-M3, Cortex-A15, ARMv8, ARM vs Thumb, and toggled `hwdiv` subfeatures; symbols are `sdiv r1, r2` and `udiv r3, r4`. Integration role is parser aliasing plus feature-conditioned encoding choice; risk is subtle because ARM and Thumb divide features are independently gated.
