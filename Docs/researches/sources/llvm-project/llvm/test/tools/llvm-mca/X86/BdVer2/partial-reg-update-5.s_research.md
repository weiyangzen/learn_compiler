# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/partial-reg-update-5.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/partial-reg-update-5.s`
Purpose: isolates a single `lzcntw %ax,%bx` as a partial-register stall microbenchmark. Important checks are 2 uOps, 2 latency, block throughput 2.0, and a timeline that shows repeated queueing even with one static instruction. Integration role is a tiny reproducer for `lzcntw` destination hazards; risk is that changes in op decomposition would rewrite the entire expected shape.
