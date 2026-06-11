# Research: sources/llvm-project/llvm/test/MC/Xtensa/windowed_invalid.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/windowed_invalid.s`
This negative suite validates `+windowed` immediate constraints for `entry`, `rotw`, and `l32e`. It checks range and alignment-like rules such as “first 3 bits should be zero” for `entry` and the `[-64,-4]` range for `l32e`. Integration role: operand validation for windowed ABI instructions. Risk is that these are not generic integer ranges; they encode ABI/format structure and are easy to get wrong.
