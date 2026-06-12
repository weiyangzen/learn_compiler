# Research: sources/llvm-project/polly/lib/Transform/DeadCodeElimination.cpp

## Purpose

`DeadCodeElimination.cpp` performs polyhedral dead iteration elimination. It restricts statement domains to only iterations that contribute to live memory effects, removing writes that are provably overwritten before they can be observed.

## Important APIs and Data Structures

- `polly::runDeadCodeElim(Scop &S, DependenceAnalysis::Result &DA)` is the public entry point.
- `DCEPreciseSteps` controls how many exact propagation steps occur before affine-hull approximation.
- `getLiveOut(Scop &S)` computes live write iterations from must-writes, may-writes, and schedule order.
- `runDeadCodeElimination(Scop &S, int PreciseSteps, const Dependences &D)` computes the live closure and restricts domains.

## Control Flow

The pass first requires valid statement-level dependences. It initializes live iterations with the last must-write to each location plus all may-write domains. It reverses RAW and reduction dependences so liveness can be propagated backward from live consumers to their producers. The loop repeatedly adds dependent producers, periodically replaces the live set with its affine hull to control complexity, intersects with the original domain, and stops at a fixed point. If domains change, dependences are recomputed.

## Dependencies

The file depends on Polly `DeadCodeElimination.h`, `DependenceInfo`, `ScopInfo`, `Options`, LLVM command-line support, and ISL union sets/maps. It uses SCoP schedules, may/must write access relations, and dependence analysis at statement granularity.

## Integration Points

`RegisterPasses.cpp` can enable this pass through `polly-run-dce`. It mutates SCoP domains before later optimization or code generation, and it requests dependence recomputation when those domains change.

## Risks

May-writes are conservatively considered live because they may cover broad or unknown regions. Approximation with affine hull can retain dead iterations, but it must not remove live ones. Dependence validity is essential; invalid or stale RAW/reduction dependences would make the backward liveness closure unsound. Recomputing dependences after mutation is necessary for downstream passes.

## Test and Build Signals

Tests should include overwritten array writes, may-write accesses, reductions, chains of RAW dependencies, approximation thresholds including `-1`, and cases with invalid dependences. Signals include restricted statement domains in SCoP dumps and recomputed dependence information after a change.
