# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-prefetchw.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-prefetchw.s`
Two-line test for `prefetch` and `prefetchw` memory hints. Both are modeled identically here as 1-uOp, 5-cycle, `0.33` throughput instructions that both may-load and may-store, so the file’s role is mostly to preserve hint-instruction table entries. Risk: hint instructions often have vague hardware behavior, so these numbers are modeling choices more than strict measurements.
