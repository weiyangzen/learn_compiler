# Research: sources/llvm-project/llvm/test/MC/ARM/thumb2-branch-ranges.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-branch-ranges.s`
Purpose: exercises out-of-range diagnostics for Thumb2 unconditional and conditional branches, while distinguishing cases that remain relocatable when the target is an ARM function. Important thresholds are documented in comments: about ±16MB for `b.w` and ±1MB for `beq.w`. Risk: highly sensitive to whether MC decides to resolve locally or defer to relocation.
