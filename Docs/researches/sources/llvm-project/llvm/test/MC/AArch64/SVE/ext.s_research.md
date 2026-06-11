# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ext.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ext.s`
Positive test for `ext z31.b, z31.b, z0.b, #imm` at the range endpoints plus a legal unpredicated MOVPRFX sequence. This guards byte-extract encoding and the exact immediate field layout.
