# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfdot.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfdot.s`
Large positive regression suite for `bfdot` under `+sme2`, verifying encode/disassemble/round-trip behavior across `za.s` with `vgx2` and `vgx4`, plain scalar RHS, indexed-lane RHS, tuple RHS, alias spellings, and wraparound register lists. It is clearly an integration stress file for MC/objdump pretty-printing and opcode selection; the main risks are copy/paste drift, manual encoding-comment mistakes, and the difficulty of auditing such a dense table.
