# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_exp.s

Source group: `group-006881-08ca790fe0f9`
Grouped report: `Docs/researches/groups/group-006881-08ca790fe0f9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_exp.s`
- Purpose: positive encoding coverage for gfx8 `exp` instructions, covering export targets, source-channel masking via `off`, modifier bits, and register edge cases.
- Important configuration: same MC test pattern as the other positive files, using `llvm-mc ... -show-encoding` for `amdgcn`/`tonga` and checking exact bytes with `FileCheck`.
- Important symbols/patterns: targets include `mrt0`, `mrtz`, `null`, `param0`, and `pos0`. Operand combinations systematically vary `off` versus `v0` across four export channels, then add modifiers `compr`, `done`, and `vm`, and finally test `v255` placement in each source slot.
- Dependencies/integration role: exercises the AMDGPU export instruction parser, encoder, and canonical printer spelling (`exp mrt0, ...`). It also locks target-number mapping and modifier-bit placement for gfx8.
- Visible encoding study notes: the first two bytes vary with channel enable/disable and flags; the later bytes hold the source VGPR numbers. The target encoding visibly changes across `mrt0`/`mrtz`/`null`/`param0`/`pos0`, making this file a compact reference for export target selection.
- Risks: positive-only and intentionally narrow. It does not cover invalid target/modifier combinations, and almost all operand variation uses `v0`/`v255`, so broader register allocation issues are outside scope.
