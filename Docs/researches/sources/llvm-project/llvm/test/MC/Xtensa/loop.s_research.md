# Research: sources/llvm-project/llvm/test/MC/Xtensa/loop.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/loop.s`
This `+loop` test covers hardware loop instructions `loop`, `loopnez`, `loopgtz` and CSR access to `lbeg`, `lend`, and `lcount`. It also uses `.fill` to create a nontrivial forward loop target. Integration role: encoder coverage for loop-control instructions and loop-state registers. Risk is branch/fixup sensitivity because loop targets use dedicated relocation/fixup handling.
