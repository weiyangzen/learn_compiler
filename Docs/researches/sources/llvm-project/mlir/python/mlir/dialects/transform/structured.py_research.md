# Research: sources/llvm-project/mlir/python/mlir/dialects/transform/structured.py

## Purpose
This module specializes generated structured transform dialect Python ops with high-level constructors. It turns Python-native values, optional type arguments, and mixed static/dynamic lists into the exact operands and attributes required by generated MLIR transform operations.

## Important APIs/Data Structures
Replacement classes include `BufferizeToAllocationOp`, `DecomposeOp`, `FuseIntoContainingOp`, `FuseOp`, `GeneralizeOp`, `InterchangeOp`, `MapCopyToThreadsOp`, `VectorizeOp`, `MatchOp`, `MultiTileSizesOp`, `PadOp`, `ScalarizeOp`, `SplitOp`, `TileUsingForOp`, `TileUsingForallOp`, and `VectorizeChildrenAndApplyPatternsOp`. Important support types are `MixedValues`, `DynamicIndexList`, `OptionalIntList`, `OptionalBoolList`, `ArrayAttr`, `StringAttr`, and `transform.AnyOpType`.

## Control Flow
Most constructors first infer omitted result handle types, then normalize mixed lists with `_dispatch_mixed_values` or `_dispatch_dynamic_index_list`, then call the generated superclass. Overloaded constructors distinguish explicit type arguments with `isinstance(..., Type)`. `FuseOp`, `TileUsingForOp`, and `TileUsingForallOp` compute loop result counts from static sizes or packed values. `MatchOp.match_op_names` converts strings into an `ArrayAttr` of `StringAttr`. `SplitOp` separates static integer chunk sizes from dynamic handles.

## Dependencies
The module depends on generated structured transform ops/enums, `mlir.ir`, the core transform dialect, and `_ods_common` helpers for list dispatch, integer-array attributes, value extraction, and operation replacement registration.

## Integration Points
It is a central Python API layer for structured transform scripts, especially those emitted by `transform.extras`. It integrates with linalg-style tiling, fusion, padding, vectorization, and matching workflows by hiding lower-level ODS constructor details.

## Risks
The overload dispatch relies heavily on runtime type checks and positional argument conventions. Computed loop counts must stay synchronized with op verifier semantics, especially for dynamic sizes, scalable sizes, packed sizes, and `use_forall`. Defaulting result handles to `AnyOpType` improves ergonomics but can obscure type-specific expectations.

## Test/Build Signals
There are no inline lit directives. Useful validation includes Python tests that construct each specialized op, FileCheck the printed transform IR, and native verifier tests for the generated structured transform operations.
