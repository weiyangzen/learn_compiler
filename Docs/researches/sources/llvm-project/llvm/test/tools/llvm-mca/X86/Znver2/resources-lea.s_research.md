# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-lea.s

Source group: `group-007160-442d9c49c642`
Grouped report: `Docs/researches/groups/group-007160-442d9c49c642_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-lea.s`
- Purpose: exhaustive test matrix for `lea` addressing forms on Znver2, varying operand size, base/index width, scale, and displacement (`0`, `-16`, `1024`).
- Important symbols/config: every addressing permutation is spelled out explicitly; output normalizes to canonical `leaw/leal/leaq`.
- Dependencies/integration: validates that all visible `lea` forms collapse to the same simple Znver2 ALU model and do not consume AGU resources despite using address syntax.
- Notable visible behavior: every variant is `1` uOp, latency `1`, throughput `0.25`, with pressure evenly split across `Zn2ALU0-3` and none on AGUs.
- Risks/study notes: high redundancy but valuable for catching parser/scheduler special cases around mixed 32/64-bit address components; confirms `lea` is treated as integer ALU work, not a memory operation.
