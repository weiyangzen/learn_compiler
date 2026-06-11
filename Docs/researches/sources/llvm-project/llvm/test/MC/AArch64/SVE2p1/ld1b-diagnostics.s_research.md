# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1b-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1b-diagnostics.s`
Negative test for `ld1b` with predicate-as-counter `pn8..pn15`. It validates vector-list shapes (`x2`/`x4`, alignment), requires `/z` predication, rejects non-counter predicates, and checks immediate-index multiples/range for `mul vl`.

Integration role: parser coverage for new structured-load forms. Study note: the immediate constraint depends on list width, which is why errors mention multiples of 4.
