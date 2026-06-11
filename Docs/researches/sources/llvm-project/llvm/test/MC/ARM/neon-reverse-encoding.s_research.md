# Research: sources/llvm-project/llvm/test/MC/ARM/neon-reverse-encoding.s

Source group: `group-006908-315ad755b6f6`
Grouped report: `Docs/researches/groups/group-006908-315ad755b6f6_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-reverse-encoding.s`
Purpose: verifies byte/halfword/word lane-reversal instructions `vrev64`, `vrev32`, and `vrev16` for `d` and `q` registers. Important symbols/config: exact `FileCheck` byte assertions distinguish reversal granularity and register width. Dependencies/integration: exercises unary shuffle-style NEON encodings and parser suffix handling. Risks/study notes: very small scope; useful as a reference for how suffix size determines reversal grouping.
