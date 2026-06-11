# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sminp-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sminp-diagnostics.s`
Purpose: negative validation for predicated `sminp`, with the same aliasing, width, predicate-mode, and restricted-predicate rules as `smaxp`. Integration role is semantic coverage for signed pairwise min. Study note: it is structurally identical to `smaxp-diagnostics.s`, which helps reveal any backend inconsistency.
