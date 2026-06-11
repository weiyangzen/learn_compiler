# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfsub.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfsub.s`
Positive MC coverage for `bfsub` with `+sme-b16b16`. It exercises `vgx2` and `vgx4` list forms plus alias spellings without explicit grouping, with standard encoding, error, unknown, and re-disassembly checks. Important symbols are `za.h[wX, imm, vgxN]` plus grouped BF16 vector lists. Risk is mostly around alias normalization and preserving distinct encodings for `vgx2` vs `vgx4`.
