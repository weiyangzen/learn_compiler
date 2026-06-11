# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqadd.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqadd.s`
Positive encode/decode matrix for `uqadd` vector-vector across all widths and immediate forms across all widths, with exact bytes and legal unpredicated `movprfx` before the immediate form. It integrates as the unsigned saturating-add counterpart to the scalar-immediate arithmetic tests, and its main risk is density: many byte literals must stay synchronized with encoder table changes.
