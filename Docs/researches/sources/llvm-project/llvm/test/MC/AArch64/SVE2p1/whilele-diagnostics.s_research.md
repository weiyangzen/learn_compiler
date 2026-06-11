# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilele-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilele-diagnostics.s`
Negative parser coverage for `whilele`, using `not llvm-mc` and exact `FileCheck` diagnostics with `[[ @LINE-1 ]]` references. Important failures are bad pattern `vlx1`, too few operands, missing PN element suffix, out-of-range `pn7`, and malformed/nonconsecutive predicate lists; the risk is expected brittleness to wording or column changes.
