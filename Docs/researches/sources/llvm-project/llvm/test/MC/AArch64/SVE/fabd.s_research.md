# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fabd.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fabd.s`
Positive MC coverage for `fabd` on `.h/.s/.d`, plus MOVPRFX-compatible sequences. Dependencies are the usual MC/disassembly harness; study this next to `fadd.s` and `fabs.s` to see the shared predicated-FP encoding skeleton.
