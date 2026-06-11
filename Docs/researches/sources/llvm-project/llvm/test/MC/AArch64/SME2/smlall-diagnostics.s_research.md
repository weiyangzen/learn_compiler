# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/smlall-diagnostics.s

Source group: `group-006720-9e2d1e549f6d`
Grouped report: `Docs/researches/groups/group-006720-9e2d1e549f6d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smlall-diagnostics.s`
- Purpose: negative diagnostics for SME2 `smlall`.
- Important symbols/config: requires `-mattr=+sme2,+sme-i16i64`, so it also tests gating of the extra `sme-i16i64` feature on top of SME2.
- Dependencies/coverage: invalid list sizes for `vgx2`/`vgx4`, invalid restricted indexed-vector registers (`z0..z15` for `.b`/`.h` forms), `w8..w11` selector register enforcement, malformed vector-select offset ranges, wrong matrix suffix (`za.h` vs expected `.d`), and `.b` lane bounds `[0, 15]`.
- Integration role, risks, study notes: this is the negative-spec counterpart to widening long multiply-accumulate forms; the long offset diagnostic is especially informative because it spells out the `immf:imml` contract directly.
