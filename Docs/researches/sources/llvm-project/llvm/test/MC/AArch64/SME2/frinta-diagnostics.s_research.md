# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/frinta-diagnostics.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/frinta-diagnostics.s`
This negative test constrains `frinta` vector-list syntax. It asserts that both operand lists must be consecutive, aligned SVE `.s` lists of the expected size, and that mixed element suffixes like destination `.s` with source `.d` are rejected. The file is small but important because these exact list-shape diagnostics are shared parser behavior for the SME2 pair/quad vector rounding family.
