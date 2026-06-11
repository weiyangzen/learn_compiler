# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1d-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1d-diagnostics.s`
Negative parser test for `ld1d`, parallel to `ld1b-diagnostics.s` but with `.d` lists and `lsl #3` scaled register offsets. It validates vector-list shape, PN counter register restrictions, `/z` predication, and `mul vl` immediate constraints.

Integration role: structured-load operand validation at 64-bit element width. Study note: scaling in the address syntax tracks element size.
