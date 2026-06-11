# Research: sources/llvm-project/llvm/lib/Transforms/IPO/SampleProfile.cpp

Source group: `group-006652-462656c85d19`
Grouped report: `Docs/researches/groups/group-006652-462656c85d19_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/SampleProfile.cpp`
Purpose: main sample-profile loader/inliner pass. It reads sample profiles, optionally salvages stale data, drives context-sensitive or flat profile annotation, performs profile-guided inlining/ICP, and emits `MD_prof` metadata.

Important symbols/configuration:
- `SampleProfileLoader` is the central class. Key methods: `doInitialization`, `runOnModule`, `runOnFunction`, `emitAnnotations`, `inlineHotFunctions`, `inlineHotFunctionsWithPriority`, `tryInlineCandidate`, `tryPromoteAndInlineCandidate`, `generateMDProfMetadata`, `buildFunctionOrder`.
- Large CLI surface controls behavior: profile file/remap file, stale/unused-profile salvage, accuracy assumptions, top-down loading, profiled call graph usage, size/cold/hot inline thresholds, replay advisor settings, ICP hotness/max promotion, overwrite of existing weights, probe cleanup.
- `GUIDToFuncNameMapper` temporarily installs GUID-to-name maps into all `FunctionSamples` when MD5 naming is used.
- `InlineCandidate` plus `CandidateQueue` implement callsite-prioritized inlining.

Dependencies:
- Profile side: `SampleProfileReader`, `FunctionSamples`, `ProfiledCallGraph`, `SampleContextTracker`, `SampleProfileMatcher`, `PseudoProbeManager`.
- IR/analysis side: `LazyCallGraph`, inline cost/advisor infrastructure, `OptimizationRemarkEmitter`, `ProfileSummaryInfo`, probe utilities, call promotion utilities, sample loader base helpers.

Integration role:
- This pass is both annotator and transformer: it may inline, promote indirect calls, merge outline profiles, update entry counts/weights, and optionally remove pseudo probes.
- It supports multiple modes: flat AutoFDO, CSSPGO, pre-inlined profiles, probe-based profiles, replay-driven inlining, ThinLTO phase-specific behavior.
- Function order can be simple module order, static top-down order, or profile-derived call-graph order.

Risks:
- Extremely configuration-heavy; behavior changes materially with profile kind and CLI defaults adjusted in `doInitialization`.
- Inline decisions may come from profile hotness, cost model, preinliner attributes, or replay advisor; debugging outcome requires tracking which path won.
- Indirect call promotion mutates value-profile metadata (`updateIDTMetaData`) and depends on history markers like `NOMORE_ICP_MAGICNUM`.
- Stale profile salvage can remap locations and names; correctness depends on `SampleProfileMatcher` output.
- Profile merging for non-inlined contexts (`ProfileMergeInlinee`) deliberately synthesizes profiles, which can bias later consumers if misunderstood.

Study notes:
- Follow lifecycle in this order: `doInitialization` -> `runOnModule` -> `buildFunctionOrder` -> `runOnFunction` -> `emitAnnotations`.
- `findFunctionSamples`/`findCalleeFunctionSamples` are the profile lookup core.
- `generateMDProfMetadata` is the metadata emission endpoint after inlining/weight propagation.
- CSSPGO-specific behavior is scattered but usually guarded by `FunctionSamples::ProfileIsCS`.
