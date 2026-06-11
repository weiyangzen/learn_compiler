# Research: sources/llvm-project/llvm/test/MC/AArch64/seh-packed-unwind.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/seh-packed-unwind.s`
Purpose: comprehensive test for Windows ARM64 packed unwind-info generation and non-generation cases.
Important symbols/configuration: many small functions (`func1`..`func19`, `notpacked_func20`, `nonpacked1`..`nonpacked17`) spanning CR modes, FP/int save mixes, PAC (`pacibsp`/`autibsp`), large frames, handlers, and unsupported shapes.
Dependencies/integration: exercises the packed unwind encoder, fallback to normal `.xdata`, and compatibility restrictions for older Windows unwinders.
Risks/study notes: one of the most ABI-relevant files here. Comments document exact exclusion rules, which are effectively assembler policy.
