# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/smlal-diagnostics.s

Source group: `group-006720-9e2d1e549f6d`
Grouped report: `Docs/researches/groups/group-006720-9e2d1e549f6d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smlal-diagnostics.s`
- Purpose: negative diagnostics for SME2 `smlal` into `za.s`.
- Important symbols/config: assembler errors are checked exactly under `+sme2`; notable diagnostics mention matrix suffix expectations, `w8..w11` selector register range, and lane bounds.
- Dependencies/coverage: invalid vector-list sizes/shapes, invalid restricted indexed-vector registers (`z0..z15`), invalid `w` selector register, malformed `immf:imml` vector-select offsets, wrong matrix suffix (`za.b` vs expected `.s`), and lane range `[0, 7]`.
- Integration role, risks, study notes: this file is valuable for understanding the nontrivial operand grammar of ZA slice selection like `za.s[w11, 6:7, vgx4]`; risk is mostly exact diagnostic-string coupling.
