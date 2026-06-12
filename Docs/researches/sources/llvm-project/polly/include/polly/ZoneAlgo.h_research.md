# Research: sources/llvm-project/polly/include/polly/ZoneAlgo.h

## Purpose

`ZoneAlgo.h` declares the base infrastructure for Polly algorithms that reason about array elements and scalar values over zones, meaning intervals between scheduled statement instances. It supports value availability, reaching definitions, PHI normalization, compatible access filtering, and known-value computation for transformations such as DeLICM-like analyses.

## Important APIs/Data Structures

- `filterKnownValInst`: filters a value-instance union map to known values.
- `ZoneAlgorithm`: protected base class for zone-based algorithms.
- Cached ISL state: parameter space, scatter space, schedule, all reads/writes, reaching definitions, compatible elements, and normalization maps.
- Access collections:
  - `AllReads`
  - `AllReadValInst`
  - `AllMayWrites`
  - `AllMustWrites`
  - `AllWrites`
  - `AllWriteValInst`
  - `WriteReachDefZone`
- PHI state:
  - `RecursivePHIs`
  - `ComputedPHIs`
  - `NormalizeMap`
  - `PerPHIMaps`
- Key methods: `computeCommon`, `computeNormalizedPHIs`, `collectCompatibleElts`, `computePerPHI`, `makeValInst`, `makeNormalizedValInst`, `computeKnownFromMustWrites`, `computeKnownFromLoad`, and `computeKnown`.
- Free helper `makeUnknownForDomain`.

## Control Flow

Construction captures the pass name, SCoP, LoopInfo, and shared ISL context. Common analysis setup collects access relations, identifies incompatible elements, computes schedules/domains/access relations, and builds zone-level reaching definitions.

The analysis models values as `ValInst` spaces. For ordinary values, `makeValInst` maps a use statement instance to the defining value instance. For PHIs that can be computed, `NormalizeMap` rewrites PHI value instances to incoming value instances. Recursive PHIs are excluded because exact transitive closure may not be available.

Known-value queries combine information from must-writes and loads. `computeKnown` can choose either or both sources and returns a relation from element zones to value instances.

## Dependencies

The header includes LLVM dense containers, small pointer sets, `isl/isl-noexceptions.h`, and `<memory>`. It forward-declares LLVM values, loops, PHIs, streams and Polly `Scop`, `ScopStmt`, `MemoryAccess`, and `ScopArrayInfo`.

The `std::shared_ptr<isl_ctx>` member is intentionally declared before ISL objects so the context is destroyed last.

## Integration Points

Derived zone algorithms use this base to reason about whether array elements contain a known value at a time interval and whether scalar or array accesses can be transformed. It connects SCoP schedule/domain/access relations with MemoryAccess metadata and LLVM value identity.

## Risks

- Zone analysis assumes certain ordering within a statement. The comments identify incompatible elements when a load follows a write to the same location or when multiple writes to the same location cannot be ordered.
- Recursive PHIs are conservatively excluded because ISL transitive closure can be approximate.
- Unknown `ValInst`s have context-dependent semantics: they can represent a specific unknown runtime value or an arbitrary wildcard-like value.
- `DefToTargetCache` uses statement pairs, relying on transformation constraints described in comments for correctness.

## Test/Build Signals

The header guard is `POLLY_ZONEALGO_H`. Debug/inspection support is exposed through `printAccesses`. Correctness tests should stress PHI normalization, recursive PHI rejection, compatible/incompatible access classification, and the distinction between known values from must-writes versus loads.
