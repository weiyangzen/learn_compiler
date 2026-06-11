# Research: sources/llvm-project/llvm/test/MC/ARM/vcvt-fixed-point-errors.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/vcvt-fixed-point-errors.s`
Purpose: enforces that fixed-point `vcvt` forms require source and destination VFP registers to be the same physical register. The file enumerates many `f16`/`f32`/`f64` and signed/unsigned combinations to prove the semantic check is shared broadly. Risk: repetitive by design, guarding against matcher holes in any variant.
