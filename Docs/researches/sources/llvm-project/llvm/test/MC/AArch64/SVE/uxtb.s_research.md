# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uxtb.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uxtb.s`
Positive test for predicated zero-extend-byte instructions to `.h/.s/.d` destinations. It verifies merge-predicate syntax (`p?/m`), multiple destination sizes, and legal use after both predicated and unpredicated `movprfx`; useful for studying predicated unary data-processing encodings.
