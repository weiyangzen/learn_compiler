# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/unary_arithmetic_predicated_z-diagnotics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/unary_arithmetic_predicated_z-diagnotics.s`
Large negative matrix for many unary predicated ops: `abs`, `cls`, `clz`, `cnot`, `cnt`, `fabs`, `fneg`, `neg`, `not`, `sxtb/h/w`, and `uxtb/h/w`. It centralizes width checks, restricted `p0..p7` enforcement, and movprfx-unpredictable diagnostics; risk is maintenance brittleness and the visible filename typo `diagnotics`.
