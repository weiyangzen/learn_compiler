# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/bsll.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/bsll.s`
Purpose: checks `xvbsll.v`, a byte-shift-left-by-vector-length style immediate operation. Role: protects one of the whole-vector byte-shuffle/slide opcodes. Risk/study note: only the upper-level mnemonic surface is visible here; semantic interpretation comes from ISA docs, not this test.
