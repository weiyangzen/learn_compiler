# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/suvdot-diagnostics.s

Source group: `group-006723-cd9b4ba0cad6`
Grouped report: `Docs/researches/groups/group-006723-cd9b4ba0cad6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/suvdot-diagnostics.s`
- Purpose: negative test for unsigned-by-signed vector dot-product `suvdot`.
- Important symbols/config: `not llvm-mc` plus `FileCheck` verifies parser and semantic diagnostics under `+sme2`.
- Covered failures: out-of-range tile-slice immediate `[0,7]`, invalid ZA select register outside `w8..w11`, invalid 4-vector list cardinality/alignment, wrong ZA suffix (`za.h` instead of `.s`), invalid `vgx2` grouping, and out-of-range byte lane `[0,3]`.
- Dependencies/integration: validates SME2-specific operand validation in the assembler frontend.
- Risks: no positive opcode coverage here; diagnostic text coupling is high.
- Study notes: this file makes the operand contract very explicit for `suvdot`: `za.s`, `vgx4`, 4-byte-vector list, `w8..w11`, and byte lanes `0..3`.
