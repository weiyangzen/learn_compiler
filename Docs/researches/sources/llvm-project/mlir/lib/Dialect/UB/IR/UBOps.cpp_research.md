# Research: sources/llvm-project/mlir/lib/Dialect/UB/IR/UBOps.cpp

## Purpose
Implements the UB dialect initialization, inlining behavior, constant materialization, and generated operation/attribute classes.

## Important APIs/data structures
`UBDialect::initialize` registers generated operations and attributes, adds `UBInlinerInterface`, and declares a promised `ConvertToLLVMPatternInterface`. `UBDialect::materializeConstant` materializes `PoisonAttr` as `PoisonOp`. `PoisonOp::fold` folds to its stored poison attribute.

## Control Flow
Dialect initialization expands generated op and attribute lists, attaches the inliner interface, and promises LLVM conversion support. Constant materialization checks whether the attribute is `PoisonAttr`; if not, it returns null. Folding returns the poison value directly.

## Dependencies
Depends on UB op headers, LLVM conversion interface declarations, inlining utilities, builders, dialect implementation support, generated dialect/op/attribute/interface includes, and LLVM type-switch utilities.

## Integration Points
The dialect can be used by canonicalization/folding via `materializeConstant` and `fold`, by inlining via `DialectInlinerInterface`, and by conversion infrastructure through the promised LLVM conversion interface.

## Risks
The LLVM conversion interface is promised but not implemented in this file; missing registration elsewhere would fail when conversion patterns are requested. The inliner permits all UB operations to inline.

## Test/build signals
Tests should cover dialect loading, `ub.poison` parsing/printing, poison constant folding, and inlining legality. Build depends on generated UB op, attribute, and interface includes.
