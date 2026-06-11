# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-statistical-profiling.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-statistical-profiling.s`
- Purpose: positive and negative coverage for Statistical Profiling Extension instructions/registers.
- Important symbols/configuration: positive runs with `+spe` and `-mcpu=neoverse-n1`; negative runs with no SPE must hide output and emit readable/writable-system-register errors.
- Dependencies: feature bit `spe`, system-register database for `PMB*`/`PMS*`, `psb csync` mnemonic handling, readonly vs writable sysreg classification.
- Integration role: ensures SPE enables both the barrier-like `psb` mnemonic and the profiling sysregs, and that missing feature falls back to unknown-register diagnostics.
- Risks: mixes feature gating, visibility, and access-permission tests; some failures may present as generic sysreg lookup problems.
- Study notes: `PMBIDR_EL1` and `PMSIDR_EL1` are explicitly read-only; this file is a good reference for writable vs readable SPE registers.
