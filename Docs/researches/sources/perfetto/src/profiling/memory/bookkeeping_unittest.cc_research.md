# Research: sources/perfetto/src/profiling/memory/bookkeeping_unittest.cc

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/bookkeeping_unittest.cc`
- Purpose: exercises `HeapTracker` behavior for replacement, free ordering, max-retained mode, multiple trackers sharing a global trie, and arbitrary operation permutations.
- Important cases: `Replace` and `ReplaceAlloc` validate address reuse; `OutOfOrder` and `ArbitraryOrder` stress sequence-number logic; `Max`/`Max2` verify dump-at-max semantics and timestamps.
- Dependencies: only visible dependency is `GlobalCallstackTrie` plus synthetic `unwindstack::FrameData` stacks and GoogleTest/Mock.
- Integration role: this is the primary executable spec for bookkeeping semantics since implementation bodies are not shown in this prompt.
- Risks surfaced by tests: empty stacks must not crash; old callstack allocations need two dump passes to GC; active size should remain stable under delayed/out-of-order frees.
- Study notes: `ArbitraryOrder` is especially useful because it asserts final state is permutation-stable even when dump calls interleave with alloc/free operations.
