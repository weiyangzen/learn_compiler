# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3b.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3b.s`
Positive `ld3b` encoding/disassembly test shared by SVE and SME. The printer canonicalizes lists like `{ z0.b, z1.b, z2.b }` into range syntax `{ z0.b - z2.b }`, so this file guards not just encoding but printer normalization and `mul vl` offset handling.
