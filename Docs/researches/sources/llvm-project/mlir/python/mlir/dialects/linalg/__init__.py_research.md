# Research: sources/llvm-project/mlir/python/mlir/dialects/linalg/__init__.py

## Purpose
Primary Python facade for Linalg, combining generated bindings, C-extension helpers, OpDSL named ops, and convenience builders.

## Important APIs/Data Structures
`transpose`, `broadcast`, `GenericOp_`, `generic`, matmul-like helpers, `ElementwiseOp_`, `elementwise`, `pack`, `unpack`, `reduce`, and `map`.

## Control Flow
Imports generated/C-extension symbols and core OpDSL ops, normalizes operands to values, infers tensor result types from outs, builds generated ops, fills builtin regions, and wraps region ops with `region_op`.

## Dependencies
`_mlirDialectsLinalg`, `_linalg_ops_gen`, `_linalg_enum_gen`, OpDSL core named ops, MLIR IR, ODS helpers, and `region_op`.

## Integration Points
Public `mlir.dialects.linalg` API for both generated named ops and runtime generic/named OpDSL emission.

## Risks
Many helpers require exactly one output; `GenericOp_` assumes non-empty outputs; default elementwise map checks use assertions.

## Test/Build Signals
Emit/print transpose, broadcast, generic, matmul, elementwise, pack/unpack, reduce, and map with tensor and memref outs.
