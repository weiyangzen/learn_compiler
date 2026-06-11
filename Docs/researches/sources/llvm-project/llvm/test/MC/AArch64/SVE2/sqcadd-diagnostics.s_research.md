# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqcadd-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqcadd-diagnostics.s`
Diagnostic coverage for `sqcadd`, checking destructive destination matching, rotation-immediate legality (`90` or `270` only), and predicated `movprfx` incompatibility. The important configuration is the immediate parser plus MC sequencing rules, not lane/index validation.
