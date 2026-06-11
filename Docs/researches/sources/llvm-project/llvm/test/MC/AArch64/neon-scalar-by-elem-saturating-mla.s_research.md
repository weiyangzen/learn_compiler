# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-by-elem-saturating-mla.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-by-elem-saturating-mla.s`
Purpose: scalar by-element tests for saturating doubling multiply-accumulate/subtract-long: `sqdmlal` and `sqdmlsl`. Important symbols are widening destination classes (`s` from `h`, `d` from `s`) and lane-indexed vector operands. Integration role is high-value coverage for a syntax family that combines scalar, widening, saturation, and by-element indexing; risk is only positive-path coverage. Study note: this file is a strong reference for the widening pattern and lane limits for saturating long scalar ops.
