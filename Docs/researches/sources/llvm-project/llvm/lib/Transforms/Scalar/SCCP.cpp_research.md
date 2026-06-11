# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/SCCP.cpp

Source group: `group-006682-e91d2e01fe82`
Grouped report: `Docs/researches/groups/group-006682-e91d2e01fe82_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/SCCP.cpp`
- Purpose: runs sparse conditional constant propagation on a single function, proving constants and dead blocks, simplifying instructions, and pruning infeasible CFG edges.

- Important symbols/configuration:
  - `runSCCP`: constructs `SCCPSolver`, seeds predicate info (`addPredicateInfo`), optionally tracks function returns, marks the entry block executable, tracks arguments from attributes, then solves until `resolvedUndefsIn(F)` reaches a fixed point.
  - Uses `Solver.simplifyInstsInBlock`, `changeToUnreachable`, `removeNonFeasibleEdges`, `removeSSACopies`, and `inferReturnAttributes`.
  - Statistics: `NumInstRemoved`, `NumDeadBlocks`, `NumInstReplaced`.

- Dependencies:
  - Requires `TargetLibraryInfo`, `DominatorTree`, and `AssumptionCache`.
  - Delegates most lattice/propagation mechanics to `Transforms/Utils/SCCPSolver.h`.
  - Uses `DomTreeUpdater` to keep dominance consistent while pruning unreachable code and infeasible edges.

- Integration role:
  - Function pass (`SCCPPass::run`) that preserves dominator-tree analysis on change.
  - Sits at the scalar simplification layer: it combines constant propagation with reachability reasoning instead of doing either in isolation.

- Risks:
  - Dead blocks are not removed immediately; the pass first rewrites their contents to `unreachable` and only deletes blocks when safe.
  - Precision and aggressiveness depend almost entirely on `SCCPSolver`; this file is mostly orchestration and cleanup.
  - The undef-resolution loop is essential; skipping it would miss foldable cases involving lattice refinement around undef.

- Study notes:
  - The pass structure is small because the solver owns the algorithmic complexity.
  - Important output effects are not just constant replacement but also CFG cleanup and inferred return attributes, so treat it as both a dataflow and canonicalization pass.
