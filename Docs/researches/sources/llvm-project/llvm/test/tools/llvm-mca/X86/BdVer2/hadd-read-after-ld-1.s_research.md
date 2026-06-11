# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/hadd-read-after-ld-1.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/hadd-read-after-ld-1.s`
Purpose: checks read-after-load behavior for memory-form `vhaddps (%rdi), %xmm1, %xmm2` after a `vshufps`. The memory horizontal add is modeled as 4 uOps and 16-cycle latency, with timeline-only focus because resource-pressure reporting is disabled. Integration role is folded-load hazard coverage; study note: this is a minimal single-iteration latency test, not a throughput benchmark.
