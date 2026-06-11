# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqrshl-diagnostics.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqrshl-diagnostics.s`
Purpose: negative validation for predicated unsigned saturating rounded variable shift-left `uqrshl`. It protects the common predicated arithmetic rules: destination/source aliasing, element-size matching, and `/m` restricted predicates.
