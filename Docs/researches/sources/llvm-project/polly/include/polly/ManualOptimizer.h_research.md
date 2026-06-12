# Research: sources/llvm-project/polly/include/polly/ManualOptimizer.h

## Purpose

`ManualOptimizer.h` declares support for pragma/metadata-directed schedule transformations. It applies loop-transformation metadata carried by ISL schedule mark nodes that `ScopBuilder` placed while constructing schedules.

## Important APIs and Data Structures

- `isl::schedule applyManualTransformations(Scop *S, isl::schedule Sched, const Dependences &D, llvm::OptimizationRemarkEmitter *ORE)` is the exported API.
- Inputs include the current `Scop`, a schedule tree, dependence information, and an optional optimization-remark emitter.
- The return value is a transformed schedule, the original schedule if unchanged, or null on error.

## Control Flow

The caller supplies a schedule tree. The optimizer walks mark nodes representing loop metadata, attempts the requested transformations, validates them against `Dependences`, and emits remarks through `ORE` when appropriate. It returns the schedule to be installed by the caller.

## Dependencies

The direct dependency is ISL's no-exception C++ API. `Scop`, `Dependences`, and `OptimizationRemarkEmitter` are forward-declared to keep the header light.

## Integration Points

This optimizer is part of schedule optimization, especially when source-level hints or loop metadata should override or constrain heuristics. It relies on `ScopBuilder` preserving loop metadata in schedule marks and on `DependenceInfo` validating transformed schedules.

## Risks

Manual transformations can be user-directed but still must be legal. The key risk is applying metadata to the wrong schedule node after prior transformations. Diagnostics also matter: returning null without useful `ORE` feedback makes user-directed optimization difficult to debug.

## Test and Build Signals

Tests should include valid and invalid loop metadata, dependence-violating transformations, unchanged schedules, and emitted optimization remarks. Build failures would usually reflect ISL schedule API changes or signature drift in `Dependences`.
