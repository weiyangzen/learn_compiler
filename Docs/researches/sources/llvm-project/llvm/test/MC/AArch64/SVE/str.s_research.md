# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/str.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/str.s`
Positive regression for storing full scalable vector or predicate registers with `str`, including plain base and extreme `mul vl` offsets. Important visible symbols are `str zN` versus `str pN`, named encodings, and raw-system fallback `<unknown>` when SVE decoding is disabled; this anchors non-element-typed SVE memory ops.
