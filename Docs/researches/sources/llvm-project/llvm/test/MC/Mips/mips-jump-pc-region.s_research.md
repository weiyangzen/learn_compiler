# Research: sources/llvm-project/llvm/test/MC/Mips/mips-jump-pc-region.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-jump-pc-region.s`
- Purpose/coverage: object/disassembly regression for `j`, `jal`, and `jalx` target encoding when code is forced into the second 256 MB region via `.org 256*1024*1024 + 12`.
- Integration/risk/study notes: depends on `llvm-mc` object emission and `llvm-objdump` decoding; the key study point is PC-region-relative jump encoding, where the upper region bits come from the branch PC and are easy to mishandle.
