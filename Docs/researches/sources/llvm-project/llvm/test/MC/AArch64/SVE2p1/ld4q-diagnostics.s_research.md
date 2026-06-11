# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld4q-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld4q-diagnostics.s`
Negative test for `ld4q`. It validates restricted predicates and an immediate that must be a multiple of 4 in `[-32,28]`.

Integration role: parser coverage for the widest tuple-quad load in this subset. Study note: immediate scaling expands with tuple width, matching the structured-load family pattern.
