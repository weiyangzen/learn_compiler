# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/umlal-diagnostics.s

Source group: `group-006723-cd9b4ba0cad6`
Grouped report: `Docs/researches/groups/group-006723-cd9b4ba0cad6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umlal-diagnostics.s`
- Purpose: negative tests for `umlal`.
- Important symbols/config: `not llvm-mc` with `+sme2`; checks both generic and precise semantic diagnostics.
- Covered failures: invalid vector-list sizes for grouped forms, invalid restricted indexed vector register (`z0..z15`), select-register range violations (`w8..w11`), invalid ZA slice notation like `4:8` or `10:12`, wrong ZA suffix (`za.b` instead of `.s`), and out-of-range lane indices `[0,7]`.
- Dependencies/integration: validates one of the more complex SME2 operand grammars, combining ZA slices, grouped lists, restricted indexed vectors, and lane operands.
- Risks: this file only covers malformed cases; positive encoding behavior must be inferred from other instruction families or separate tests not shown here.
- Study notes: the diagnostics reveal the shape of `umlal` syntax clearly: ZA `.s` tile slices, `w8..w11` selectors, grouped `vgx2`/`vgx4` source lists, and indexed halfword lanes constrained to `0..7`.
