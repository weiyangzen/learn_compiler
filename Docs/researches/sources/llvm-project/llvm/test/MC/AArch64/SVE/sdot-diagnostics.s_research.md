# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sdot-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sdot-diagnostics.s`
Negative coverage for `sdot`; it validates legal accumulator widths (`.s` with `.b`, `.d` with `.h`), rejects illegal indexed-vector base registers, checks lane ranges `[0,3]` or `[0,1]`, and marks predicated `movprfx` predecessors as unpredictable. This is one of the richer diagnostics files because it spans width rules, lane indexing, restricted indexed-register classes, and sequencing hazards.
