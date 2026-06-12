# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shape/IR/Shape.h

## Purpose
Public C++ entry header for the Shape dialect. It exposes generated types, operations, dialect declarations, and small helper functions for shape/extent tensor handling.

## Important APIs/data structures
- `shape::getExtentTensorType` builds ranked `tensor<?xindex>` or fixed-rank extent tensor types.
- `shape::isExtentTensorType` tests extent tensor types.
- `shape::getShapeVec` attempts to extract shape values from an SSA input.
- Generated type classes are included from `ShapeOpsTypes.h.inc`; generated op classes and dialect declarations are included from `ShapeOps.h.inc` and `ShapeOpsDialect.h.inc`.

## Control flow
Clients include this header to construct/query Shape dialect types and operations. Helper functions bridge between shape dialect values and builtin shaped/tensor types.

## Dependencies
Depends on bytecode, builtin ops, dialect/op infrastructure, symbol tables, call/cast/control-flow/function/infer-type/side-effect interfaces, and generated Shape TableGen outputs.

## Integration points
Used by Shape transforms, shape reification pipelines, canonicalizers, parsers/printers, and any dialect that emits or consumes Shape ops.

## Risks
Generated include availability is mandatory. `getShapeVec` can fail, so callers must handle dynamic/unknown/error shapes.

## Test/build signals
Build validates generated include integration. Tests should cover extent tensor helpers, `shape.shape`/`shape.size` parsing, and operation construction through generated classes.
