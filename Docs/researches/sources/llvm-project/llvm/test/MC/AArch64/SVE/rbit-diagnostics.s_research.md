# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/rbit-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/rbit-diagnostics.s`
Negative test for predicated `rbit`; it verifies the restricted predicate requirement `p0..p7` without element suffix by rejecting `p8/m`. This is parser-level guard coverage for a common SVE constraint; risk is dependence on the exact restricted-predicate diagnostic wording.
