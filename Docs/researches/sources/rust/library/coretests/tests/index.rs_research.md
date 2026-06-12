# Research: sources/rust/library/coretests/tests/index.rs

## Purpose
This file validates the unstable `core::index::Clamp` behavior for slice indexing ranges. It checks how different range forms are clamped against slice bounds.

## Important APIs/Data Structures
The tests exercise `core::index::Clamp`, `core::slice::SliceIndex`, and range types from both `core::range` and `core::ops`, including `Range`, `RangeInclusive`, `RangeFrom`, `RangeTo`, `RangeToInclusive`, and `RangeFull`.

## Control Flow
Each test constructs an input range and expected clamped result for a fixed length, then asserts equality. There are paired tests for `core::range` and `core::ops` range wrappers where both forms exist.

## Dependencies
The file depends on the `const_index`, `slice_index_methods`, `sliceindex_wrappers`, and `one_sided_range` style feature surface enabled by the crate root.

## Integration Points
It integrates with core slice indexing internals and ensures range-clamping semantics remain compatible for library code using unstable index wrapper APIs.

## Risks
Boundary bugs are the main risk: off-by-one behavior for inclusive end bounds, clamping starts past length, and preserving full-range behavior.

## Test/Build Signals
Passing tests indicate stable clamped output across all standard range shapes accepted by the API.
