# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/movaz.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/movaz.s`
Exhaustive positive coverage for `movaz`, spanning tile-to-vector-list moves from `za.d` with `vgx2`/`vgx4`, and scalar/vector extraction from `za?h`/`za?v` in `.q/.d/.s/.h/.b` forms. Important symbols/configuration are the implicit/explicit `vgx` normalization, the split horizontal/vertical tile banks (`h` vs `v`), and selector register space `w12..w15`; the test also checks unknown decoding when `-sme2p1`. Integration role is major ABI-relevant MC coverage because these encodings map directly to tile register extraction semantics; study note: use this file as the best visible reference for how LLVM prints and encodes `movaz` operand families.
