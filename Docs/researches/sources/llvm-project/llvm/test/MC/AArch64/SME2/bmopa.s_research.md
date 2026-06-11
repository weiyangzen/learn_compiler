# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bmopa.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bmopa.s`
Positive encoding coverage for `bmopa` under `+sme2`. It locks tile, predicate, and source-vector encodings for `za0.s`..`za3.s` with masked predicates and 32-bit vector elements. Standard run lines verify missing-feature errors, decode-as-unknown without SME2, and reassembly stability. Study note: compare with `bfmopa.s` to see the same operand class pattern applied to `.s` rather than `.h` BF16 elements.
