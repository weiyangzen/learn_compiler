# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-srmask.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-srmask.s`
Large sysreg-name test for mask/alias registers such as `SCTLRMASK_*`, `CPACRMASK_*`, `CPTRMASK_EL2`, `SCTLR2MASK_*`, `CPACRALIAS_EL1`, `SCTLRALIAS_EL1`, `TCRMASK_*`, `TCR2MASK_*`, `TCRALIAS_EL1`, `ACTLRMASK_*`, and `ACTLRALIAS_EL1`, all in `mrs` and `msr` forms. Its role is exhaustive table coverage for a new family of related registers, with the main risk being EL-specific name/encoding mix-ups across many near-identical entries.
