# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/CallSiteSplitting.cpp

Source group: `group-006670-1527e9e33654`
Grouped report: `Docs/researches/groups/group-006670-1527e9e33654_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/CallSiteSplitting.cpp`
- Purpose: splits a call site across two predecessors when predecessor-local facts can constrain arguments, exposing better constants/non-nullness to later optimizations.
- Important symbols/configuration: hidden option `callsite-splitting-duplication-threshold`; helpers `recordCondition`, `addConditions`, `canSplitCallSite`, `splitCallSite`, `shouldSplitOnPredicatedArgument`, and `shouldSplitOnPHIPredicatedArgument`.
- Core logic: supports two visible modes: predecessor predicate constraints from `icmp eq/ne` against constants, and PHI-fed constant arguments at block entry. It duplicates the pre-call prefix plus the call into split blocks, adjusts arguments/attributes, then reassembles values with PHIs in the original tail block.
- Dependencies: `DominatorTree` via `DomTreeUpdater`, `TargetTransformInfo` for duplication cost, cloning/local utilities, and IR pattern matching.
- Integration role: function pass preserving `DominatorTreeAnalysis` when changed.
- Risks/study notes: only `CallInst` is supported, not `InvokeInst`; exactly two predecessors are required; self-edges, EH pads, `IndirectBrInst`, convergent/nondDuplicable calls, and large pre-call prefixes block transformation. `musttail` handling is specialized and fragile by design because the original tail block can be deleted.
