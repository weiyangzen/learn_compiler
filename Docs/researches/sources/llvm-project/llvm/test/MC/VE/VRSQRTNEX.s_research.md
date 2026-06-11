# Research: sources/llvm-project/llvm/test/MC/VE/VRSQRTNEX.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VRSQRTNEX.s`
Tests `.nex` variants of reciprocal sqrt (`vrsqrt.*.nex`, `pvrsqrt.*.nex`). Dependencies are extra mode-bit parsing plus same operand grammar as `VRSQRT.s`. Role is protecting a subtle suffix that could easily be dropped during refactors.
