# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld3q-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld3q-diagnostics.s`
Negative parser test for `ld3q`. It mirrors `ld2q-diagnostics.s` but with a multiple-of-3 immediate constraint in range `[-24,21]`.

Integration role: validates tuple-size-specific addressing rules for 3-register quad loads. Study note: this file is mostly about immediate scaling semantics.
