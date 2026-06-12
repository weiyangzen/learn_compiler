# Research: sources/llvm-project/mlir/include/mlir/Dialect/PDL/IR/PDLTypes.td

## Purpose
Declares PDL dialect handle types and reusable TableGen type constraints.

## Important APIs/Data Structures
Defines `AttributeType`, `OperationType`, `RangeType`, `TypeType`, and `ValueType`. `RangeType` has an `elementType` parameter, inferred-context builder, custom assembly, and verifier declaration. Also defines constraints `PDL_AnyType`, `PDL_RangeOf`, and `PDL_InstOrRangeOf`.

## Control Flow
The file is declarative. Generated type verification ensures range element types are valid. TableGen constraints guide operation verification and generated builders at compile time.

## Dependencies
Includes MLIR attr/type base definitions and `PDLDialect.td`.

## Integration Points
`PDLOps.td` and `PDLInterpOps.td` use these types to model handles to MLIR attributes, operations, values, types, and ranges. The generated type classes are exposed through `PDLTypes.h`.

## Risks
Range types must only wrap valid PDL element types. Incorrect constraints would permit invalid pattern IR or reject legal mixed single/range forms. The custom assembly for `RangeType` is part of stable textual IR.

## Test/Build Signals
TableGen type generation and compilation are basic signals. Parser/printer tests for all PDL types, especially `!pdl.range<...>`, and verifier tests for illegal range element types are important.
