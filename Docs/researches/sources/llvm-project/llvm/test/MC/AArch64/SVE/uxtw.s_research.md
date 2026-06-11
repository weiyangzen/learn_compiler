# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uxtw.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uxtw.s`
Positive test for predicated zero-extend-word into `.d` destinations only. It is the narrowest member of the `uxt*` family, so its main role is locking down the single legal width combination and MOVPRFX-safe form.
