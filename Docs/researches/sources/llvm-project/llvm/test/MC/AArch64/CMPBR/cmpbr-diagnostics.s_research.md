# Research: sources/llvm-project/llvm/test/MC/AArch64/CMPBR/cmpbr-diagnostics.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/CMPBR/cmpbr-diagnostics.s`
Purpose: negative assembler diagnostics for the AArch64 `cmpbr` extension. Important content spans many compare-and-branch mnemonics (`cbgt`, `cblt`, `cbge`, `cbhi`, `cblo`, `cbhs`, `cbeq`, `cbne`, `cbh*`, `cbb*`) with checks for three error classes: invalid/unenodable branch offsets, invalid operands, and out-of-range immediate compare values. Dependencies/integration: `llvm-mc` with `-mattr=+cmpbr` piped to `FileCheck`. Risks/study notes: the breadth is the point; it documents expected diagnostic wording for nearly the full mnemonic family.
