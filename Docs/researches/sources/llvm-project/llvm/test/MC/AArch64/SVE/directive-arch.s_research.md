# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/directive-arch.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/directive-arch.s`
Positive directive test for `.arch armv8-a+sve` and `.arch armv8-a+sve2`, verifying that enabling `sve2` also implies `sve`. It is a minimal but important integration check for feature propagation in the target parser.
