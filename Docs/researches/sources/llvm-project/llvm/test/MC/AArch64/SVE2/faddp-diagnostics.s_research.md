# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/faddp-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/faddp-diagnostics.s`
Purpose: negative semantic checks for predicated floating pairwise add `faddp`. It enforces destination/source register identity, bans `.b`, rejects element-size mismatches, requires `/m` rather than `/z`, and restricts predicates to `p0..p7`. Integration role is operand-validation coverage for predicated floating reductions; risk is dependence on exact validator partitioning between “invalid element width” and “invalid operand.” Study note: the restricted-predicate check is a recurring SVE2 pattern for these predicated arithmetic forms.
