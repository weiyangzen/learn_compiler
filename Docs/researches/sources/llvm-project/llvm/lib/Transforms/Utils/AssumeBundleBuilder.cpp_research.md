# Research: sources/llvm-project/llvm/lib/Transforms/Utils/AssumeBundleBuilder.cpp

Source group: `group-006686-c9264218e702`
Grouped report: `Docs/researches/groups/group-006686-c9264218e702_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/AssumeBundleBuilder.cpp`
- Purpose: preserves inferred knowledge across transformations by materializing operand-bundle-based `llvm.assume` calls and simplifying/reducing those assumes afterward.
- Important symbols: global flags `ShouldPreserveAllAttributes` and `EnableKnowledgeRetention`; `canonicalizedKnowledge()` normalizes facts like nonnull/alignment/dereferenceable to stripped pointer bases; `AssumeBuilderState` collects `RetainedKnowledge`, optionally updates existing assumes instead of creating new ones, and builds final `AssumeInst`s; public entry points are `buildAssumeFromInst`, `salvageKnowledge`, and `simplifyRetainedKnowledge`.
- Simplification path: `AssumeSimplify` removes redundant knowledge already implied by attributes or dominating assumes, merges compatible assumes within a block, and cleans up empty assumes. Statistics/debug counter track created/merged/removed assumes.
- Dependencies: uses `AssumptionCache`, `AssumeBundleQueries`, `ValueTracking`, `DominatorTree`, operand bundle APIs, and `Local.h` deadness helpers.
- Integration role: exposes both builder and simplifier new PM passes; `AssumeBuilderPass` tries to salvage knowledge for every instruction, `AssumeSimplifyPass` canonicalizes and compresses the result.
- Risks: correctness depends on dominance/context checks (`isValidAssumeForContext`) and attribute monotonicity assumptions (“higher is better” for integer attrs); there is a visible bug-like issue in `AssumeBuilderPass::run` where `if (!Changed) PreservedAnalyses::all();` does not return, so the function always falls through to a non-`all()` preserved set.
- Study notes: distinguish two concerns: capturing facts from instructions/calls/memory accesses, then minimizing the assume footprint. The canonicalization of pointer-based knowledge is central to deduplication.
