# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/shadd-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/shadd-diagnostics.s`
Purpose: negative tests for predicated `shadd`, enforcing destination/source aliasing, equal element sizes, `/m` predicate mode, and restricted predicate range. Integration role is semantic coverage for signed halving add. Study note: these predicated arithmetic files form a consistent mini-framework inside the SVE2 MC tests.
