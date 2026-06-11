# Research: sources/llvm-project/llvm/tools/llvm-profgen/CSPreInliner.h

Source group: `group-007211-a499e8d7df24`
Grouped report: `Docs/researches/groups/group-007211-a499e8d7df24_research.md`

## `sources/llvm-project/llvm/tools/llvm-profgen/CSPreInliner.h`
Purpose: declares the pre-inliner data structures and API.

Important symbols/configuration:
- `ProfiledInlineCandidate`: `(FunctionSamples*, CallsiteCount, SizeCost)`.
- `ProfiledCandidateComparer`: priority ordering favors zero-size callees, then hotter callsites, then smaller size, then GUID for determinism.
- `ProfiledCandidateQueue`: `PriorityQueue` specialization.
- `CSPreInliner`: constructor plus `run()`, with helpers for candidate discovery, ordering, size estimation, and decision-making.

Dependencies:
- Includes `ProfiledBinary.h`, `ProfileCommon.h`, `SampleProf.h`, `ProfiledCallGraph.h`, `SampleContextTracker.h`.

Integration role:
- Defines the contract consumed by `llvm-profgen` profile generation code when CSSPGO pre-inlining is enabled.

Risks:
- Comments indicate correctness and quality depend on consistency between call-target counts and context entry counts.
- Header exposes mutable heuristic-driven behavior but not the option definitions; those come from the `.cpp` and external sample-profile loader globals.

Study notes:
- The comparator is the clearest statement of prioritization policy.
- `UseContextCost`, `ContextTracker`, `Binary`, and `Summary` are the pass’s entire working state.
