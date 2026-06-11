# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/bfcvtnt.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bfcvtnt.s`
Positive one-case encoding file for `bfcvtnt z?.h, p?/m, z?.s`; it exists mainly to pin the opcode and feature string for a small but distinct BF16 conversion mnemonic. Risk is low-volume coverage, but the exact encoding and gating are fixed.
