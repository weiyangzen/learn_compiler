# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-rdrand.s

Source group: `group-007168-a3d950ab70ed`
Grouped report: `Docs/researches/groups/group-007168-a3d950ab70ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-rdrand.s`
Purpose: cover hardware RNG instruction `rdrand` for 16/32/64-bit destinations. The checks deliberately model all three forms as very expensive side-effecting ops (`100` uOps, latency `100`, throughput `25.00`) with pure ALU pressure and no load/store flags. Integration role is similar to wait instructions: keep `llvm-mca` from assuming cheap deterministic execution for entropy-producing instructions. Risk: these values are likely conservative placeholders, so they are good for scheduler safety but poor proxies for true hardware timing.
