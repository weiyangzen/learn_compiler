# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfvcp-invalid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfvcp-invalid.s`
Purpose: Negative tests for SiFive custom vector coprocessor instructions that forbid destination/source register-group overlap.
Important symbols/configuration: Uses `--mattr=+v,+xsfvcp`; exercises `sf.vc.v.vvw`, `sf.vc.v.xvw`, `sf.vc.v.ivw`, `sf.vc.v.fvw` with overlapping `vd`/source groups.
Dependencies/integration: Relies on assembler operand validation after feature enablement. Confirms overlap checking for widening/coproc vector forms rather than feature gating.
Risks/study notes: The exact column (`:18`) is asserted, so operand parsing layout matters. Good reference for where LLVM enforces vector register-group alias rules on custom instructions.
