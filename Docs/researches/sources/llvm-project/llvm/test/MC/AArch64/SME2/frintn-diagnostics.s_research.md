# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/frintn-diagnostics.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/frintn-diagnostics.s`
This diagnostics file does for `frintn` what the previous diagnostics files do for `frinta` and `frintm`: it fixes the invalid-list and invalid-suffix behavior. The useful detail is that the expected error text explicitly requires the first register to be a multiple-of-2 for 2-register lists. Integration risk is again string brittleness rather than semantic complexity.
