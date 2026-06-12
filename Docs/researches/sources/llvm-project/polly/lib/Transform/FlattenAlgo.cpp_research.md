# Research: sources/llvm-project/polly/lib/Transform/FlattenAlgo.cpp

## Purpose

`FlattenAlgo.cpp` implements the schedule-flattening algorithm used by the debugging-oriented flatten schedule pass. It reduces multi-dimensional ISL scatter schedules into fewer dimensions when bounds permit a semantics-preserving encoding.

## Important APIs and Data Structures

- `polly::flattenSchedule(isl::union_map Schedule)` is the exported algorithm.
- Internal bound predicates include `isDimBoundedByConstant`, `isDimBoundedByParameter`, and `isVariableDim`.
- ISL helpers include `subtract`, `multiply`, `scheduleProjectOut`, and `scheduleExtractDimAff`.
- Flattening strategies are `tryFlattenSequence` and `tryFlattenLoop`.

## Control Flow

`flattenSchedule` checks the number of scatter dimensions. Zero or one dimension is returned unchanged. For fixed first dimensions, it first tries sequence flattening: split by each lexicographically first sequence value, recursively flatten the remainder, compute the extent of the next dimension, normalize by its lower bound, and append an accumulated offset. If that fails, it tries loop flattening: recursively flatten the remaining dimensions, compute a constant extent, and encode the first dimension as a stride times that extent plus the normalized sub-schedule. As a fallback it retries sequence flattening even for variable dimensions.

## Dependencies

The file depends on Polly `FlattenAlgo.h`, `ISLTools`, `ISLOStream`, `PollyDebug`, LLVM debug support, and ISL no-exception C++ objects such as union maps, maps, sets, values, and union piecewise affine expressions.

## Integration Points

`FlattenSchedule.cpp` calls this function on a SCoP schedule restricted to domains and then installs the result back into the SCoP. The separation from the pass wrapper allows unit testing the algorithm without linking the full LLVM pass infrastructure.

## Risks

The algorithm assumes bounded schedule dimensions for safe flattening. If bound checks are too permissive, flattened schedules could collide or reorder instances. If they are too strict, flattening simply returns the original schedule. Sequence flattening can create many pieces; the comments explicitly warn that retrying sequence flattening may blow up piece counts. ISL null results signal failed transformations and must be propagated conservatively.

## Test and Build Signals

Tests should cover already-flat schedules, fixed statement-order dimensions, loop-like dimensions with constant sub-extents, parameter-bounded sequences, unbounded dimensions, mixed statement spaces, and null/failure fallbacks. Useful signals are exact ISL map output and preservation of schedule ordering.
