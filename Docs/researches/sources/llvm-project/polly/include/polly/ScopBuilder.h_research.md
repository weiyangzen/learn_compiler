# Research: sources/llvm-project/polly/include/polly/ScopBuilder.h

## Purpose

`ScopBuilder.h` declares the builder that converts a detected static control region into Polly's SCoP IR. It constructs domains, statements, schedules, memory accesses, scalar dependences, assumptions, alias checks, reductions, and invariant-load metadata.

## Important APIs and Data Structures

- `class ScopBuilder final` owns construction state and returns ownership through `std::unique_ptr<Scop> getScop()`.
- Constructor inputs include `Region`, `AssumptionCache`, `AAResults`, `DataLayout`, `DominatorTree`, `LoopInfo`, `ScopDetection`, `ScalarEvolution`, and `OptimizationRemarkEmitter`.
- Important internal groups are domain builders, condition builders, access builders, alias-group builders, scalar/PHI dependence builders, invariant-load hoisting helpers, and schedule builders.
- `ModelReadOnlyScalars` is an external option that controls scalar modeling behavior.
- Alias groups use `AliasGroupTy` and `AliasGroupVectorTy`; schedule construction uses `LoopStackElementTy` and `LoopStackTy`.

## Control Flow

Construction starts with `buildScop`, which creates the SCoP for a region. It builds basic-block domains and invalid-domain maps, propagates control constraints, creates statements for blocks or non-affine subregions, builds access functions, models scalar and PHI dependences, finalizes/canonicalizes access relations, builds alias checks, handles invariant loads and reductions, then constructs the schedule tree. `getScop()` transfers the finished SCoP to the caller.

## Dependencies

The header includes `ScopInfo.h`, `Support/ScopHelper.h`, and LLVM `ArrayRef`/`SetVector`. It relies on the detection context from `ScopDetection`, the SCoP model from `ScopInfo`, ISL sets/maps, ScalarEvolution expressions, alias analysis, dominance, loop info, data layout, and optimization remarks.

## Integration Points

`ScopInfo` uses this builder to lazily create `Scop` objects for valid regions. SCoP detection supplies valid regions and required invariant-load information. Later passes depend on the builder's domains, schedules, access relations, alias checks, and reduction annotations.

## Risks

This is a high-risk boundary because it translates LLVM IR semantics into a polyhedral model. Incorrect domain propagation, unsigned-condition handling, invariant-load assumptions, alias grouping, or scalar/PHI modeling can cause wrong-code. Access dimensionality and base-pointer canonicalization must stay consistent with `ScopArrayInfo`. Compile-time risk is also present through large ISL domains and alias checks.

## Test and Build Signals

Tests should cover affine and non-affine regions, branches/switches, unsigned comparisons, scalar dependences, PHIs and exit PHIs, memory intrinsics/calls, invariant load hoisting, reductions, alias checks, and schedule construction. Build failures often surface when `ScopInfo`, `ScopDetection`, LLVM analysis APIs, or ISL wrappers change.
