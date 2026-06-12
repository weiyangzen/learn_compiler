# Research: sources/llvm-project/mlir/test/mlir-pdll/Parser/include/ops.td

## Purpose
Provides a range of operation shapes for PDLL parser tests.

## Important APIs/Data Structures
Defines `Test_Dialect` plus ops with empty, single, optional, variadic, multi-result, and multi-variadic operands/results; includes attribute constraints such as `ConfinedAttr<I64Attr, [IntNonNegative]>`.
Local definitions observed: `Test_Dialect`; `OpAllEmpty`; `OpAllSingle`; `OpAllOptional`; `OpAllVariadic`; `OpMultipleSingleResult`; `OpMultiVariadic`.

## Control Flow
The file includes `interfaces.td`, then declares operation forms consumed by PDLL parser tests for name, operand, attribute, result, and cardinality handling.

## Dependencies
Depends on local `include/interfaces.td` and `mlir/IR/OpBase.td`.

## Integration Points
Used as a parser fixture under the PDLL test subtree while the directory local config excludes includes from direct testing.

## Risks
Fixture definitions are intentionally broad; parser tests may depend on exact op names and cardinalities.

## Test/Build Signals
Parser tests should resolve `test.all_empty`, `test.all_single`, optional/variadic forms, and multi-result forms.

Source length: 35 lines.
