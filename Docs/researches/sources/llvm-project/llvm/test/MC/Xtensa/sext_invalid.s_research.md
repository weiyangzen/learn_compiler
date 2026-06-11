# Research: sources/llvm-project/llvm/test/MC/Xtensa/sext_invalid.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/sext_invalid.s`
This negative `+sext` test ensures the `sext` immediate must be in `[7, 22]`, rejecting `6`. Integration role is operand validation for the extension. Risk is low but the lower-bound constraint is non-obvious enough to justify a dedicated test.
