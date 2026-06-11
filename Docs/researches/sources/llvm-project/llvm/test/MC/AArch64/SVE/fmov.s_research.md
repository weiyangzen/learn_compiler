# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmov.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmov.s`
- Large positive table for SVE `fmov` forms: zero-immediate broadcast, unpredicated FP-immediate broadcast, and predicated FP-immediate copy.
- Important observations: `#0.0` on unpredicated forms disassembles as integer `mov zN.<t>, #0`; predicated forms stay `fmov`; the predicated immediate lattice matches `fcpy`, while the unpredicated lattice matches `fdup`.
- This file is a central alias/canonicalization reference for LLVM’s SVE assembler and disassembler. Risk: any mnemonic-printing policy change will touch many checks here.
