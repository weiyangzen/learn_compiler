# Research: sources/llvm-project/mlir/lib/Conversion/ShapeToStandard/ShapeToStandard.td

## Purpose
This TableGen file defines declarative rewrite patterns for converting high-level shape constraints into `shape.cstr_require` operations.

## Important APIs/data structures
It includes `PatternBase.td` and `ShapeOps.td`. `BroadcastableStringAttr` and `EqStringAttr` are native code calls that create diagnostic string attributes. `CstrBroadcastableToRequire` and `CstrEqToRequire` are declarative `Pat` rewrites.

## Control Flow
`shape.cstr_broadcastable` rewrites to `shape.cstr_require(shape.is_broadcastable(...), "required broadcastable shapes")`. `shape.cstr_eq` rewrites to `shape.cstr_require(shape.shape_eq(...), "required equal shapes")`.

## Dependencies
The file depends on Shape dialect op TableGen definitions and MLIR pattern generation. It is compiled into `ShapeToStandard.cpp.inc`.

## Integration Points
Both `ShapeToStandard.cpp` and `ConvertShapeConstraints.cpp` include the generated rewrite implementation. The latter adds the final conversion from require to control-flow assert.

## Risks
The generated rewrites rely on downstream availability of `shape.is_broadcastable`, `shape.shape_eq`, and `shape.cstr_require` lowerings. Diagnostic strings are fixed in native code calls.

## Test/build signals
Build success requires `mlir_tablegen(... -gen-rewriters)`. Tests should verify declarative rewrites fire before the manual `cstr_require` lowering.
