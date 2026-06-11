# Research: sources/llvm-project/llvm/test/MC/VE/CVTDS.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/CVTDS.s`
Tests `cvt.d.s` from single to double, again allowing register or immediate sources. This ensures the assembler/disassembler agree on source-type suffix handling. Risk/study note: immediate sources for FP conversions are parser conveniences worth preserving.
