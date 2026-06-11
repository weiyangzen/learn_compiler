# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st3w-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st3w-diagnostics.s`
Negative diagnostics for `st3w`, covering multiples-of-3 VL offsets `[-24,21]`, `lsl #2` scalar offsets, restricted predicates, contiguous triple lists, malformed class/count cases, and `movprfx` unpredictability. Integration role is parser-semantic validation for structured word stores, with the same maintenance risk as sibling width variants.
