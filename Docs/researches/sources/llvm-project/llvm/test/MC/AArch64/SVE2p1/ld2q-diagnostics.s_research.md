# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld2q-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld2q-diagnostics.s`
Negative test for `ld2q` tuple loads. It checks restricted predicates, rejects bad predication, and validates `mul vl` immediate must be a multiple of 2 within `[-16,14]`.

Integration role: parser coverage for tuple-size-aware immediate scaling. Study note: the immediate constraint is tied to tuple width, not element size alone.
