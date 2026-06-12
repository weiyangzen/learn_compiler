# Research: sources/llvm-project/polly/include/polly/ScheduleOptimizer.h

## Purpose

`ScheduleOptimizer.h` declares the top-level ISL schedule optimizer used by Polly. It applies schedule transformations to a `Scop`, using target information and optimization remarks.

## Important APIs and Data Structures

- `void runIslScheduleOptimizer(Scop &S, llvm::TargetTransformInfo *TTI, llvm::OptimizationRemarkEmitter *ORE)` is the entry point.
- Inputs are the mutable SCoP, target transform info, and remark emitter.

## Control Flow

The phase manager invokes this after SCoP construction, dependence analysis, simplification, and optional transformations. The optimizer reads domains, accesses, and dependences from the SCoP, constructs/updates an ISL schedule tree, applies target-aware transformations, and writes the new schedule back to the SCoP.

## Dependencies

The header forward-declares `TargetTransformInfo` and depends on the `Scop` model. Implementation integrates with ISL, dependence analysis, schedule-tree transforms, manual optimizer, and matmul optimizer.

## Integration Points

This corresponds to the `Optimization` phase in `PhaseManager.h`. It is the central gateway for heuristic schedule transformations and likely calls APIs from `ManualOptimizer.h`, `MatmulOptimizer.h`, and `ScheduleTreeTransform.h`.

## Risks

Schedule optimization is correctness-sensitive: every transformed schedule must respect dependences. Target-aware parameters can affect profitability and legality. Diagnostics should explain rejected optimizations because performance behavior can otherwise appear opaque.

## Test and Build Signals

Tests should inspect optimized schedules, generated loop structure, and correctness under dependence constraints. Build signals include changes to TTI, ORE, `Scop`, or ISL schedule APIs.
