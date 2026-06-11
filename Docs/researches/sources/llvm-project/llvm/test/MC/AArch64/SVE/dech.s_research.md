# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/dech.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/dech.s`
Positive encoding/disassembly test for `dech`, with the same pattern space as the other `dec*` files. Compare it with `decb/decd/decw` to understand how element-size selection changes opcode fields while preserving syntax.
