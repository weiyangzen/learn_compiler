# Research: sources/llvm-project/llvm/test/tools/llvm-mca/JSON/X86/instruction-tables-multiple-regions.s

Source group: `group-007065-d556e715738f`
Grouped report: `Docs/researches/groups/group-007065-d556e715738f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/JSON/X86/instruction-tables-multiple-regions.s`
- Purpose: JSON regression for nested named MCA regions, verifying both outer and inner region emission.
- Important visible checks: `foo` spans four `addl` instructions, `bar` spans the middle two; JSON emits two `CodeRegions` with `"Name": "foo"` and `"Name": "bar"`. All visible instructions share Haswell add metrics: latency `1`, `1` uOp, throughput `0.25`.
- Integration/risk/study notes: this exercises region-stack handling, not just scheduling. The outer region includes the full enclosed instruction stream while the inner region is emitted separately, so parser changes around nesting would break this quickly; like the anonymous-region test, `ResourcePressureInfo` also carries a synthetic total row.
