# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ctermne.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ctermne.s`
Positive test for `ctermne` on both 32-bit and 64-bit scalar registers, including zero registers. It guards encoding differences from `ctermeq` while reusing the same standard MC/disassembler harness.
