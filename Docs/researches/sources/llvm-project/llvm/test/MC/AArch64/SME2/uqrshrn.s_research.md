# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/uqrshrn.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/uqrshrn.s`
Positive test for `uqrshrn`, encoding narrowing right-shift-round variants from `{z?.s-z?.s}` to `z?.b` and `{z?.d-z?.d}` to `z?.h`. Like the sibling `uqrshr.s`, it relies on stable decimal immediate printing and full MC round-trip coverage. Its integration role is to lock opcode bits distinct from `uqrshr` while reusing the same parser shape. Risk is modest redundancy: much semantic validation is delegated to the diagnostics file.
