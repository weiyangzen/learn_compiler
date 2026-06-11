# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch_extension-sec.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch_extension-sec.s`
Purpose: checks TrustZone enable/disable with `.arch_extension sec`/`nosec`. Important symbol is `smc #0`, with v6 base rejection and v6k/v7 acceptance behavior; integration is security-extension gating by base architecture; risk is only one secure-world instruction.
