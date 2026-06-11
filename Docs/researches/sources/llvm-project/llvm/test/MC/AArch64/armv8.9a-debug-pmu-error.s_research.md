# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-debug-pmu-error.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-debug-pmu-error.s`
Focused negative sysreg test for a PMUv3p9 addition. It asserts that `PMZR_EL0` is write-only by rejecting `mrs x3, PMZR_EL0` even when `+ite` and newer architecture levels are enabled. This is a permissions regression more than a feature-gating test.
