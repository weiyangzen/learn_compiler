# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/shsub-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/shsub-diagnostics.s`
Purpose: negative tests for predicated `shsub`, enforcing destination/source aliasing, equal widths, `/m` predicate use, and restricted predicate range. Integration role is validator coverage for signed halving subtract. Study note: structure is identical to `shadd-diagnostics.s`, confirming shared operand rules.
