# Research: sources/llvm-project/llvm/test/MC/Xtensa/Core/registers.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/Core/registers.s`
This is a minimal special-register parsing test proving that `xsr a8, 3` prints as `xsr a8, sar`. It exists mainly to ensure the numeric-to-symbolic mapping is wired up in the printer/parser. Integration role is very narrow but ABI-relevant because special register numbering must stay stable. Study note: this is the smallest Xtensa special-register alias example in the set.
