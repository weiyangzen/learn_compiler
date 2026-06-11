# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1b-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1b-diagnostics.s`
Negative test for non-temporal byte store `stnt1b`, covering VL offset range `[-8,7]`, source width restrictions to `.b`, unsuffixed restricted predicates, singleton vector-list syntax, and `movprfx` hazards. This file’s study value is that non-temporal stores look like regular stores but have stricter source-type rules and a distinct single-vector list spelling.
