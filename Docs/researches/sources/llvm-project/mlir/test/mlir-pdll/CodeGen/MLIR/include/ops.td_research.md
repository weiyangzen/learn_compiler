# Research: sources/llvm-project/mlir/test/mlir-pdll/CodeGen/MLIR/include/ops.td

## Purpose
Provides a small op fixture for PDLL MLIR codegen tests.

## Important APIs/Data Structures
Defines `Test_Dialect` and `OpWithResults` with one fixed i64 result and one variadic i64 result.
Local definitions observed: `Test_Dialect`; `OpWithResults`.

## Control Flow
Included by PDLL tests to resolve generated MLIR operation references.

## Dependencies
Depends on `mlir/IR/OpBase.td`.

## Integration Points
Supports codegen tests without requiring the full test dialect sources.

## Risks
Only result modeling is covered; operand-heavy tests need separate fixtures.

## Test/Build Signals
PDLL codegen should recognize `test.with_results` and variadic result metadata.

Source length: 9 lines.
