# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1w-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1w-diagnostics.s`
Negative test for `ld1w`, structurally the same as `ld1b/ld1h/ld1d` but using `.s` lists and `lsl #2`. It validates vector-list shape, PN counters, predication mode, and `mul vl` immediate multiples/range.

Integration role: structured word-load operand validation. Study note: immediate constraints again depend on 2-register vs 4-register list width.
