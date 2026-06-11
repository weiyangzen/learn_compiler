# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/and.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/and.s`
Positive encoding file for `and`, including logical immediates, vector-vector, predicated vector-vector, and predicate-result forms, plus alias canonicalization (`mov` for `and p?, p?/z, p?, same`). Risks guarded here are logical-immediate encode/decode symmetry, alias printing, and movprfx compatibility.
