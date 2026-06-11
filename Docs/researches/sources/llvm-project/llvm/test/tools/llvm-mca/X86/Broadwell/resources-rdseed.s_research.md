# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-rdseed.s

Source group: `group-007097-cc3f3e5040d7`
Grouped report: `Docs/researches/groups/group-007097-cc3f3e5040d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-rdseed.s`
- Purpose: checks `rdseed` 16/32/64-bit forms.
- Important symbols/configuration: all forms are 1 uOp, latency 100, throughput 0.25, side-effecting; port pressure is evenly split over ports 0/1/5/6.
- Dependencies/integration: validates Broadwell’s conservative `rdseed` model as a long-latency special instruction.
- Risks: the extremely high latency and low throughput are likely policy-driven and could change independently of ordinary execution tables.
- Study notes: useful contrast with `rdrand`; same domain, very different performance model.
