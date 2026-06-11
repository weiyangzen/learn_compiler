# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/use-debug-info-line-info.s

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/use-debug-info-line-info.s`
Purpose: ensures symbolizer prefers line info derived from debug info when available, rather than blindly trusting the line table. Important symbols are `foo`, the `line 0` location on the `bar` call, and deliberately invalid file strings (`<invalid>`, empty comp dir) that force the output to `??:0:0`. Dependencies are DWARF CU/subprogram parsing, location handling, and line-source precedence rules. Integration role is guarding a subtle policy choice; risk is mixed-source precedence regressions.
