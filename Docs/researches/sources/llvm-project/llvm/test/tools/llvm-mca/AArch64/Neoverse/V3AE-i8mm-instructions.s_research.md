# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V3AE-i8mm-instructions.s

Source group: `group-007052-c7dd11fa722d`
Grouped report: `Docs/researches/groups/group-007052-c7dd11fa722d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V3AE-i8mm-instructions.s`
- Purpose: verifies instruction-table costs for integer 8-bit matrix multiply / mixed-sign dot-product instructions.
- Important symbols/config: covers `smmla`, `sudot`, `ummla`, `usdot`, `usmmla`; inputs come from `../Inputs/i8mm-instructions.s`.
- Visible performance model: every listed form is `1` uOp, latency `3`, throughput `0.50`, with balanced pressure on `V3AEUnitV0/V1`. Indexed-dot and full-vector forms are modeled identically here.
- Dependencies/integration role: locks down Neoverse-V3AE scheduling for AArch64 i8mm extension instructions and related mixed-sign dot products.
- Risks/study notes: no timeline/forwarding checks, so this only protects nominal instruction costs. The useful pattern is uniformity: all these i8mm operations are treated as same-cost vector execution primitives in this model.
