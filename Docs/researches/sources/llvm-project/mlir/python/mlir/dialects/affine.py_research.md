# Research: sources/llvm-project/mlir/python/mlir/dialects/affine.py

## Purpose
Adds handwritten convenience behavior on top of generated affine dialect Python bindings, primarily ergonomic builders for `affine.for` and `affine.if` operations and a generator-style `for_` helper.

## Important APIs/Data Structures
Important APIs/data structures include the replacement `AffineForOp` class, `AffineIfOp`, the `for_` helper, properties `body`, `induction_variable`, `inner_iter_args`, `then_block`, and `else_block`, and helper imports from `_ods_common` for accepting op/result/value inputs.

## Control Flow
`AffineForOp.__init__` normalizes integer, SSA-value, or `AffineMap` bounds, checks operand counts against map inputs, collects iter_arg result types, calls the generated base builder, and appends a body block with index induction variable plus loop-carried arguments. `for_` creates the op and yields the induction variable and optional iter args inside an insertion point. `AffineIfOp.__init__` validates integer-set operand arity, constructs then/optional else regions, and exposes block accessors.

## Dependencies
Depends on generated `_affine_ops_gen`, the affine `_Dialect`, `mlir.ir` classes such as `AffineMap`, `AffineMapAttr`, `IntegerSet`, `IndexType`, `InsertionPoint`, `Block`, and `_ods_common` conversion helpers.

## Integration Points
Integrated with the generated affine binding by re-registering operation classes with `replace=True`. User code imports `mlir.dialects.affine` to get Pythonic constructors while preserving generated op names and native registration.

## Risks
Risks include strict arity validation for affine maps/sets, rejecting multi-result operations as concrete bounds, body block creation assumptions, and generator misuse if callers do not use `for_` in a context-manager-compatible way. Bounds passed as values become identity maps, which may surprise callers expecting symbol semantics.

## Test/Build Signals
Build signals are generated affine op and enum bindings plus this Python file in the dialect binding target. Test signals should construct constant-map and SSA-bound loops, iter_args, `for_` helper insertion, affine if with/without else, and error cases for wrong operand counts or invalid bound types.
