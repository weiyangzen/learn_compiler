# Research: sources/llvm-project/polly/lib/Transform/ZoneAlgo.cpp

## Purpose

`ZoneAlgo.cpp` implements shared zone-analysis utilities for Polly passes that reason about array element values between scheduled statement instances. It models scatter-space timepoints and half-open zones between them, computes reaching definitions for array writes and scalar definitions, identifies compatible array elements, represents value instances (`ValInst[]`), and normalizes PHI values to their incoming definitions when possible.

## Important APIs and Data Structures

- `polly::makeUnknownForDomain(isl::union_set Domain)`: creates unknown value mappings.
- `polly::filterKnownValInst(const isl::union_map &UMap)`: removes mappings to unknown values.
- `ZoneAlgorithm`: base class for zone-based algorithms such as DeLICM.
- Important members include `Schedule`, `ScatterSpace`, `CompatibleElts`, `AllReads`, `AllWrites`, `AllWriteValInst`, `AllReadValInst`, `WriteReachDefZone`, `NormalizeMap`, and PHI caches.
- Key methods include `collectCompatibleElts`, `computeCommon`, `computeNormalizedPHIs`, `computePerPHI`, `makeValInst`, `makeNormalizedValInst`, `getDefToTarget`, `getScalarReachingDefinition`, `computeKnownFromMustWrites`, `computeKnownFromLoad`, and `computeKnown`.

## Control Flow

Construction captures the SCoP schedule, intersects it with current domains, and derives parameter and scatter spaces. `collectCompatibleElts` scans each statement for array elements that violate zone assumptions, such as same-statement load-after-store, unordered region writes after loads, and multiple same-location stores unless they write the same value.

`computeCommon` resets aggregate maps, walks all latest array accesses, records reads and writes, records known written values when they can be represented, and computes write reaching-definition zones with `computeReachingWrite`. Reads of LLVM loads are mapped to value instances. Writes are mapped to known `ValInst[]` when single-valued must-writes or zero memsets make the written value clear; otherwise they map to unknown.

`computeNormalizedPHIs` first finds recursive PHIs and excludes them. For normalizable PHI reads, it computes the incoming statement instance that precedes each PHI read, maps PHI `ValInst[]` to incoming `ValInst[]`, resolves transitive normalization, and records the resulting normalization map. Later `makeNormalizedValInst` applies that map to values.

The `computeKnown` family combines knowledge from must-writes and loads, producing maps from element-zone pairs to known value instances.

## Dependencies

The file depends on `ZoneAlgo.h`, `ScopInfo`, `GICHelper`, `ISLTools`, `VirtualInstruction`, LLVM statistics, optimization remarks, loop information, and ISL set/map algorithms. It calls shared support routines such as `computeReachingWrite`, `convertZoneToTimepoints`, `beforeScatter`, `distributeDomain`, `intersectRange`, `singleton`, and `simplify`.

## Integration Points

`ZoneAlgorithm` is a protected base for transform passes that need scalar and array value lifetime information. It integrates with `Scop`, `ScopStmt`, `MemoryAccess`, `ScopArrayInfo`, LLVM `LoopInfo`, and optimization diagnostics. Its compatibility checks report missed optimization remarks through the function context.

The value-instance representation bridges LLVM values, SCEVs, statement instances, and ISL tuple ids. The PHI normalization path integrates with Polly's modeled PHI reads and incoming writes.

## Risks

The analysis assumes reads occur at the beginning of a timepoint and writes at the end. Same-statement access ordering, especially in region statements, is a major correctness boundary. Incompatible arrays are excluded wholesale by array element universe to avoid expensive ILP solving, which is safe but conservative.

Recursive PHIs are deliberately excluded because exact transitive closure is required. Undefined behavior context, removed statements, may-writes, non-single-valued writes, and values that cannot be represented as `ValInst[]` degrade to unknown values. The greedy and conservative nature of zone consumers means results can depend on processing order.

## Test and Build Signals

Tests should cover compatible and incompatible access patterns, same-value double stores, load-derived known values, must-write-derived known values, zero memset handling, scalar reaching definitions, inter-statement value translation, PHI normalization, and recursive PHI rejection. Useful signals include `polly-zone` statistics for compatible arrays, incompatible arrays, recursive PHIs, normalizable PHIs, and executed PHI normalizations, plus optimization remarks for rejected access patterns.
