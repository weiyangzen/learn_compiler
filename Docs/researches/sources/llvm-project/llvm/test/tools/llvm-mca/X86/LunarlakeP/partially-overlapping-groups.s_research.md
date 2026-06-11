# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/partially-overlapping-groups.s

Source group: `group-007125-88cf5b6b9012`
Grouped report: `Docs/researches/groups/group-007125-88cf5b6b9012_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/partially-overlapping-groups.s`
- Purpose: regression test for issue `#57548`; the visible requirement is “do not crash” when simulating instructions that consume partially overlapping resource groups.
- Important configuration: `-mcpu=lunarlake -all-views=false -summary-view`, so the test only checks the summary numbers rather than full tables or timeline data.
- Important symbols: two `vpsllw` forms followed by `vpand`, mixing `%xmm` and `%ymm` operands in a way that evidently exercises the problematic overlapping-group accounting path.
- Dependencies/integration role: depends on Lunarlake scheduler/resource-group definitions and `llvm-mca`’s resource accounting logic. This is primarily a stability/regression test rather than a detailed throughput characterization test.
- Risks: the assertions are intentionally shallow. If the crash disappears but resource attribution subtly regresses, this file may not catch it as long as the high-level totals still match.
- Study notes: `300` instructions becoming `500` uOps over `100` iterations shows these three instructions are not all single-uOp in the model. The checked `Block RThroughput: 1.0` suggests the bug was around correct grouping/overlap handling, not overall inability to schedule the sequence.
