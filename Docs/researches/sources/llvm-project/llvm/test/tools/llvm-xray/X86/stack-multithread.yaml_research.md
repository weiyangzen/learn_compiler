# Research: sources/llvm-project/llvm/test/tools/llvm-xray/X86/stack-multithread.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/stack-multithread.yaml`
Purpose: exercises per-thread and aggregate stack summaries over three threads with different call shapes. Important configuration is `--per-thread-stacks` vs `--aggregate-threads`, with checks for leaf-sum and leaf-count orderings across stacks like `#1 -> #2 -> #3`, `#2 -> #3`, and recursive `#1 -> #1`. Dependencies are thread partitioning, aggregation, and ranking logic. Integration role is multithreaded stack-analysis coverage; risk is output ordering/counting drift.
