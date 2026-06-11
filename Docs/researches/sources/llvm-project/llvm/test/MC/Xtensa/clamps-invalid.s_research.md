# Research: sources/llvm-project/llvm/test/MC/Xtensa/clamps-invalid.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/clamps-invalid.s`
This is a narrow negative test for `+clamps`, verifying that `clamps` only accepts immediates in `[7, 22]`. Integration role is operand validation for an extension instruction with a nontrivial immediate domain. Risk is low but the immediate rule is unusual enough that it deserves a dedicated guard.
