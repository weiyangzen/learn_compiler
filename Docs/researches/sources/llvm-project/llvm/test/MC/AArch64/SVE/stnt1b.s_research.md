# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1b.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1b.s`
Positive encode/decode regression for `stnt1b`, checking aliasing between bare `z0.b` and `{ z0.b }`, VL-scaled immediates, and byte-sized register-offset `[x0, x0]` with no shift. It integrates as the non-temporal byte-store counterpart to the structured-store family.
