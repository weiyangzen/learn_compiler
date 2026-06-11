# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4b.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4b.s`
Positive `ld4b` regression shared by SVE and SME. It checks base, scalar+scalar, and `mul vl` encodings, plus canonical disassembly of four-register ranges; this is printer-sensitive because the output compresses lists to `{ zN.b - zM.b }`.
