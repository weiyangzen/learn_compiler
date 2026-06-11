# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/usmop4a-64.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/usmop4a-64.s`
Positive `.d` form coverage for `usmop4a`, requiring `+sme-mop4,+sme-i16i64` and checking that the disassembler goes unknown when `sme-mop4` is removed. Important symbols are the `za?.d` forms and their exact encodings; risk is mis-gating or alias confusion between 32-bit and 64-bit opcode spaces.
