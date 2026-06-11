# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8r-sysreg.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8r-sysreg.s`
Very large sysreg exposure test for Armv8-R: `VSCTLR_EL2`, `MPUIR_*`, `PRENR_*`, `PRSELR_*`, base `PRBAR/PRLAR`, numbered `PRBAR1..15`/`PRLAR1..15` across EL1/EL2, in both `mrs` and `msr`, and with `x0` and `x30`. It validates that R-profile sysreg tables are stable across `+v8r` and `cortex-r82` with other features toggled off; risk is sheer breadth, since any numbering or EL-specific mapping error will surface here.
