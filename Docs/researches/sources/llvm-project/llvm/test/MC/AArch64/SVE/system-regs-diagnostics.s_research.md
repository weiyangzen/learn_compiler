# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/system-regs-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/system-regs-diagnostics.s`
Negative system-register test using both `+sve` and no-SVE configurations. It checks that `ID_AA64ZFR0_EL1` is read-only even with SVE enabled, and that `ID_AA64ZFR0_EL1`/`ZCR_EL{1,2,3,12}` are rejected as readable/writable system registers when `+sve` is absent; integration role is feature-gated system-register name validation rather than instruction encoding.
