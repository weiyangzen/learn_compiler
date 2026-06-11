# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/svdot-diagnostics.s

Source group: `group-006723-cd9b4ba0cad6`
Grouped report: `Docs/researches/groups/group-006723-cd9b4ba0cad6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/svdot-diagnostics.s`
- Purpose: negative test for signed vector dot-product `svdot`.
- Important symbols/config: same `not llvm-mc` + `FileCheck` pattern as other diagnostics files.
- Covered failures: out-of-range slice immediate, bad select register, invalid list length/alignment, wrong ZA suffix (`za.b` when `.s` expected), and illegal grouping (`vgx2` where the tested form expects `vgx4`).
- Dependencies/integration: validates operand checking for both `.s` and `.d`-family `svdot` syntax.
- Risks: sensitive to exact diagnostic phrasing; it does not cover lane-range errors here, unlike `suvdot-diagnostics.s`.
- Study notes: this file is useful for understanding that `svdot` has multiple operand families, but the visible diagnostics emphasize the 4-vector byte-source form and ZA suffix rules.
