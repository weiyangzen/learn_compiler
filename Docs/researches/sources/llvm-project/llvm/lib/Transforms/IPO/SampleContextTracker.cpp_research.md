# Research: sources/llvm-project/llvm/lib/Transforms/IPO/SampleContextTracker.cpp

Source group: `group-006652-462656c85d19`
Grouped report: `Docs/researches/groups/group-006652-462656c85d19_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/SampleContextTracker.cpp`
Purpose: manages context-sensitive sample profiles as a trie of calling contexts for CSSPGO, enabling lookup, promotion, merging, and recovery of base/contextual profiles.

Important symbols/configuration:
- `ContextTrieNode` stores `FuncName`, optional `FunctionSamples*`, optional accumulated `FuncSize`, `CallSiteLoc`, parent pointer, and child map keyed by `FunctionSamples::getCallSiteHash`.
- `SampleContextTracker` builds the trie from `SampleProfileMap`, maintains `FuncToCtxtProfiles`, and maps `FunctionSamples` back to trie nodes via helper APIs declared in the header.
- Key operations: `getContextSamplesFor(DILocation)`, `getCalleeContextSamplesFor`, `getIndirectCalleeContextSamplesFor`, `getBaseSamplesFor`, `promoteMergeContextSamplesTree`, `createContextLessProfileMap`.

Dependencies:
- Uses debug inline stacks (`DILocation`) to reconstruct runtime context.
- Relies on `FunctionSamples`, `SampleContext`, `LineLocation`, and GUID/name conversion when `UseMD5` is enabled.

Integration role:
- Consumed by sample-profile loading to answer “what profile applies at this instruction/callsite/context?”
- Handles cases where previously inlined contexts are no longer inlined by promoting/merging subtree samples into a synthetic top-level/base profile.
- Tracks context state transitions such as `RawContext`, `InlinedContext`, `MergedContext`, `SyntheticContext`.

Risks:
- Child lookup for indirect calls scans all children at a callsite (`getHottestChildContext`), explicitly noted as potentially slow.
- Tree mutation during promotion/merge is subtle: moved nodes must update parent pointers and each `FunctionSamples`’s associated context node.
- Top-level and synthetic merging can lose original context granularity; later decisions using `SyntheticContext` must treat that as degraded precision.

Study notes:
- `getContextFor(const DILocation *)` is the key debug-info-to-trie resolver.
- `getBaseSamplesFor(..., MergeContext=true)` explains how context profiles are collapsed back into base profiles when needed.
- `moveContextSamples` plus recursive parent/sample repair is the critical correctness path during promotion.
