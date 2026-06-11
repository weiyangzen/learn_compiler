# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/udot-diagnostics.s

Source group: `group-006723-cd9b4ba0cad6`
Grouped report: `Docs/researches/groups/group-006723-cd9b4ba0cad6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/udot-diagnostics.s`
- Purpose: negative test suite for unsigned dot-product `udot`.
- Important symbols/config: `not llvm-mc` with `+sme2`; diagnostics are asserted literally.
- Covered failures: select register outside `w8..w11`, select offset outside `[0,7]`, out-of-range lane index `[0,3]`, and restricted vector-register violations for indexed operands (`z0..z15` constraint).
- Dependencies/integration: validates the front-end restrictions for several `udot` operand families.
- Risks: no explicit vector-list cardinality diagnostics here; this file complements, rather than replaces, positive form coverage in `udot.s`.
- Study notes: the presence of restricted-ZPR errors is important because many indexed SME2 forms deliberately limit the indexed source register bank.
