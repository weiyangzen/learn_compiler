# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-cmpxchg.s

Source group: `group-007114-c26b1298abf6`
Grouped report: `Docs/researches/groups/group-007114-c26b1298abf6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-cmpxchg.s`
Purpose: verifies modeled costs for `cmpxchg8b`, `cmpxchg16b`, and their `lock`-prefixed spellings on Haswell. Important symbols are the four instructions plus checks showing both load and store behavior, large uOp counts (`14` and `19`), and broad port usage across execution and memory resources. Dependencies are the same `llvm-mca`/`FileCheck` path and Haswell X86 model; this test guards atomic compare-exchange scheduling data. Risks: `lock` forms are expected to match unlocked numbers here, so if the model should distinguish them more strongly this test would not catch that; no semantic atomicity is exercised. Study notes: both instructions are modeled as heavy read-modify-write operations, with `cmpxchg16b` materially costlier than `cmpxchg8b`.
