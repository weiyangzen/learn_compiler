# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sub-diagnostics.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sub-diagnostics.s`
Purpose: broad negative coverage for SME2 `sub` into ZA tiles.
Important symbols/configuration: validates row select register range (`w8..w11`), row offset range `[0,7]`, matrix suffix correctness (`za.s`/`za.d` only in shown forms), legal `vgx2` vs `vgx4` grouping, and strict vector-list alignment/type rules.
Dependencies/integration: exercises one of the more complex parser paths here: ZA matrix operands, optional implicit `vgx` aliases, grouped sources, and optional third source vector/group.
Risks/study notes: many checks intentionally omit the mnemonic on the `CHECK-NEXT` line because the parser points at the operand tail; this file is a good map of semantic constraints.
