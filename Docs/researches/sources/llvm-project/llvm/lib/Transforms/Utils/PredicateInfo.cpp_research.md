# Research: sources/llvm-project/llvm/lib/Transforms/Utils/PredicateInfo.cpp

Source group: `group-006694-af42f9f8d943`
Grouped report: `Docs/researches/groups/group-006694-af42f9f8d943_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/PredicateInfo.cpp`
Purpose: builds predicate-aware SSA copies that encode facts learned from branches, switches, and `llvm.assume`, enabling downstream analyses/transforms to reason about path-sensitive constraints.

Important symbols/configuration: `PredicateInfoBuilder` drives collection and renaming; `ValueDFS` plus `ValueDFS_Compare` sort defs/uses in dominator order without a full SSA renaming walk; `processBranch()`, `processSwitch()`, and `processAssume()` synthesize `PredicateBranch`, `PredicateSwitch`, `PredicateConditionAssume`, and `PredicateBundleAssume`; `materializeStack()` inserts no-op `BitCastInst` copies as actual IR anchors. `MaxCondsPerBranch` bounds condition decomposition.

Dependencies/integration: uses `DominatorTree`, `AssumptionCache`, pattern matching, `BumpPtrAllocator`, and custom predicate classes from the header. Printer/verifier passes build temporary predicate info and annotate IR output; `replaceCreatedSSACopys()` cleans up printer-created copies.

Risks: `verifyPredicateInfo()` is currently empty, so verifier pass is structural only; inserted “SSA copies” are real instructions and must be cleaned by clients that use temporary predicate info; deep logical chains are truncated at 8 visited conditions; several “TODO: make this an assertion” paths show tolerated imprecision in `RenamedOp`/constraint recovery.

Study notes: key idea is lazy materialization of predicate copies only when a dominated use appears. Also note separate handling of phi-edge uses (`LN_Last`) versus split-block or assume-local defs.
