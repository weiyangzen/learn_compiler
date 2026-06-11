# Research: sources/llvm-project/llvm/tools/llvm-profgen/CSPreInliner.cpp

Source group: `group-007211-a499e8d7df24`
Grouped report: `Docs/researches/groups/group-007211-a499e8d7df24_research.md`

## `sources/llvm-project/llvm/tools/llvm-profgen/CSPreInliner.cpp`
Purpose: implements a context-sensitive sample-profile “pre-inliner” that predicts global inlining decisions and mutates context profiles accordingly before final profile emission.

Important symbols/configuration:
- CLI knobs: `EnableCSPreInliner`, `UseContextCostForPreInliner`, `SamplePreInlineReplay`, `CSPreinlMultiplierForPrevInl`.
- Stats: `PreInlNumCSInlined`, `PreInlNumCSNotInlined`, and limit-hit counters.
- Core methods:
  - `buildTopDownOrder()` builds a hotness-pruned profiled call graph and processes SCCs in reverse order.
  - `getInlineCandidates()` walks child contexts in the `SampleContextTracker` trie, using callsite counts or callee head samples.
  - `shouldInline()` computes a threshold from summary cold/hot cutoffs and optionally biases toward prior compiler inline decisions.
  - `processFunction()` performs bounded greedy inlining via `ProfiledCandidateQueue`.
  - `run()` applies the full pass and prunes non-inlined context profiles.

Dependencies:
- Uses `ProfiledBinary` for size estimation, `SampleContextTracker` and `ContextTrieNode` for context-tree traversal, `ProfileSummaryBuilder` for hot/cold thresholds, `ProfiledCallGraph` plus SCC iteration for ordering.

Integration role:
- Sits between raw context-profile collection and final sample-profile output. Its goal is to reduce context-profile size and better approximate cross-module/ThinLTO inline effects.

Risks:
- Heuristics are machine-code-size based, not LLVM IR size based; the file notes this mismatch explicitly.
- Thresholding depends on summary percentiles and global flags, so changes elsewhere can shift profile shape materially.
- `buildStaticFuncMap`/GUID remapping is not here; this pass assumes context names already line up.
- Replay mode fully trusts prior inlining marks, which can preserve existing bias rather than recomputing.

Study notes:
- The key state mutation is `markContextSamplesInlined` plus `ContextShouldBeInlined`/`InlinedContext` attributes.
- The pass is greedy, priority-queue driven, and size-budget constrained, not a full inliner cost model.
