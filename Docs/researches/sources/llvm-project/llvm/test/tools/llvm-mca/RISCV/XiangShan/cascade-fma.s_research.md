# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/XiangShan/cascade-fma.s

Source group: `group-007079-993401343a96`
Grouped report: `Docs/researches/groups/group-007079-993401343a96_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/XiangShan/cascade-fma.s`
- Purpose: validates XiangShan Nanhu’s cascaded FMA behavior for `fmadd.s`.
- Important symbols/config: one instruction repeated by default `llvm-mca` iterations; comment notes target CPI is 3, and checks use the default 100-iteration aggregate.
- Dependencies/integration: depends on the XiangShan resource model exposing four `XS2FMAC` lanes and on `llvm-mca`’s steady-state throughput reporting.
- Risks/study notes: single-op latency is `5`, but throughput is `0.25`, with pressure evenly spread across all four FMAC units. Total cycles `305` for 100 ops reflects warmup/drain around a 4-wide FMA backend rather than a simple latency-bound model.
