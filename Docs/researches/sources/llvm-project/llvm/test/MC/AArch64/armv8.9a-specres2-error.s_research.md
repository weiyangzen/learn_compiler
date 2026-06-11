# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-specres2-error.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-specres2-error.s`
Parser diagnostics for `cosp`: one case misses the required register after `rctx`, another uses an invalid operand pair `x0, x1`. The test’s value is in exact human-facing error wording for FEAT_SPECRES2 operand validation.
