# Research: sources/llvm-project/polly/include/polly/FlattenAlgo.h

## Purpose

`FlattenAlgo.h` declares the standalone algorithm behind schedule flattening. The intent is to reduce the number of scatter dimensions in an `isl::union_map` schedule without changing the relative execution order of statement instances.

## Important APIs and Data Structures

- `isl::union_map flattenSchedule(isl::union_map Schedule)` is the only exported API.
- The input and output are ISL union maps, meaning the algorithm is schedule-relation oriented rather than tied to `Scop`.

## Control Flow

A caller passes an existing schedule relation to `flattenSchedule`. The algorithm recursively attempts to combine dimensions where order preservation is possible. If dimensions cannot be combined, for example because a dimension is unbounded, the returned schedule may retain the original structure.

## Dependencies

The only direct dependency is `isl/isl-noexceptions.h`. This separation is deliberate: the header comments say it avoids requiring unit tests for the algorithm to link against LLVM.

## Integration Points

`FlattenSchedule.h` exposes the SCoP pass wrapper that applies this algorithm to a `Scop`. Tests can target this header's algorithm-level API directly with ISL inputs, while Polly phases use the pass wrapper.

## Risks

The correctness requirement is strict: flattening must preserve relative order. A too-aggressive merge of scatter dimensions can change program semantics. Conversely, a conservative algorithm may leave schedules unchanged, which is acceptable because the feature is primarily for readability/debugging rather than optimization.

## Test and Build Signals

Unit tests can construct small union-map schedules and assert equal ordering before and after flattening, including bounded and unbounded dimensions. Build signals are simple because the header is lightweight; failures are likely to involve ISL C++ wrapper availability or API changes.
