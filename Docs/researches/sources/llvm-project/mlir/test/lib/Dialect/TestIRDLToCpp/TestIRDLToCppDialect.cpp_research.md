# Research: sources/llvm-project/mlir/test/lib/Dialect/TestIRDLToCpp/TestIRDLToCppDialect.cpp

## Purpose
This file includes the IRDL-generated C++ dialect and defines a test conversion pass over generated operations.

## Important APIs/Data Structures
Important classes are `TestOpConversion`, `TestRegionConversion`, and `ConvertTestDialectToSomethingPass`. Generated operations include `BeefOp`, `BarOp`, `HashOp`, and `ConditionalOp`.

## Control Flow
The pass builds rewrite patterns, marks `BeefOp` and `ConditionalOp` illegal, marks generated replacements and SCF ops legal, then runs `applyPartialConversion`. `BeefOp` is replaced with `BarOp` plus a following `HashOp`; `ConditionalOp` is replaced with `scf::IfOp`.

## Dependencies
It depends on generated `test_irdl_to_cpp.irdl.mlir.cpp.inc`, SCF dialect, pass and conversion infrastructure, and generated IRDL C++ APIs.

## Integration Points
`registerIrdlTestDialect` inserts the generated dialect. `registerTestIrdlTestDialectConversionPass` exposes `test-irdl-conversion-check`.

## Risks
The pass uses assertions to validate generated adaptor structure and region shape, so malformed tests may crash in assertions rather than produce diagnostics. Generated API changes require synchronized updates.

## Test and Build Signals
Build verifies IRDL-generated dialect declarations. Lit tests can load the generated dialect and run `test-irdl-conversion-check` to check conversion results.
