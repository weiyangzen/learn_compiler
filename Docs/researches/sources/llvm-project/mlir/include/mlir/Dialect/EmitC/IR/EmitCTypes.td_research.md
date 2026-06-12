# Research: sources/llvm-project/mlir/include/mlir/Dialect/EmitC/IR/EmitCTypes.td

## Purpose
Defines EmitC-specific type constraints and type definitions.

## Important APIs/Data Structures
Important definitions include constraints `EmitCType`, `EmitCIntegerType`, `EmitCFloatType`, base `EmitC_Type`, and types `EmitC_ArrayType`, `EmitC_LValueType`, `EmitC_OpaqueType`, `EmitC_PointerType`, `EmitC_SignedSizeT`, `EmitC_PtrDiffT`, `EmitC_SizeT`, plus `EmitC_LValueOf` constraints.

## Control Flow
TableGen emits type classes, parsers/printers, builders, verifiers, and shaped type interface support for arrays. Operation definitions use these constraints to restrict operands/results to representable C/C++ types.

## Dependencies
Depends on EmitC base and MLIR type/shape TableGen support.

## Integration Points
Generated type classes are included by `EmitC.h` and referenced throughout EmitC op and transform code.

## Risks
C/C++ type spelling and MLIR type semantics must stay aligned. Pointer/lvalue nesting, array shapes, and opaque types are easy places to admit invalid source-level constructs.

## Test/Build Signals
Build signals are generated `EmitCTypes.*.inc`. Tests should parse/print every EmitC type, verify invalid element types, and exercise op constraints using pointer, lvalue, array, and size types.
