# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64e.s

Source group: `group-006745-d0abbcdc5857`
Grouped report: `Docs/researches/groups/group-006745-d0abbcdc5857_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64e.s`
- Purpose: feature-gating test for pointer authentication instructions.
- Important symbols/config: same `pacia x0, x1` line is assembled once for generic `arm64--` expecting failure, and once for `arm64e--` expecting success and exact encoding.
- Dependencies: target-feature inference from triple (`pa` availability) and instruction matcher gating.
- Integration role: ensures arm64e enables PA instructions while generic arm64 still rejects them by default.
- Risks: only one PA instruction is sampled.
- Study notes: the error text explicitly names the required feature: `instruction requires: pa`.
