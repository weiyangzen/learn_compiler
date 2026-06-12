# Research: sources/llvm-project/mlir/test/lib/Dialect/DLTI/TestDataLayoutQuery.cpp

## Purpose
Defines a pass for querying MLIR data layout information and materializing/printing results for tests.

## Important APIs/Data Structures
- `TestDataLayoutQuery` is an operation pass.
- Uses `DataLayoutAnalysis`, DLTI attributes, and helper `convertTypeSizeToAttr`.
- Depends on `TestOps.h` for test operations that request data-layout queries.

## Control Flow
The pass obtains data layout information for operations, inspects query attributes or test ops, converts sizes to attributes, and updates/prints results. It validates that DLTI layout data is visible through analysis.

## Dependencies
- TestOps, DataLayoutAnalysis, DLTI dialect, BuiltinAttributes, and Pass support.

## Integration Points
- Registered by `registerTestDataLayoutQuery()`.
- CMake links it with `MLIRDLTIDialect`, `MLIRPass`, and `MLIRTestDialect`.

## Risks
- Data layout results depend on nearest layout specs in IR; moving attributes changes answers.
- Tests can conflate DLTI parsing failures with query failures.

## Test/Build Signals
Test signal is deterministic attributes or output representing queried type sizes/layout properties.
