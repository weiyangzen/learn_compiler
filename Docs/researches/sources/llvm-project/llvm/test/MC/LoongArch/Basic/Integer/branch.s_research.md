# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/branch.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/branch.s`
Basic branch/jump encoding matrix for LoongArch integer branches. Important symbols are `beq/bne/blt/bge/bltu/bgeu`, zero-compare branches, unconditional `b/bl`, and `jirl`; it integrates as core control-flow opcode coverage. Risk is low and the file is easy to use as a quick branch mnemonic map.
