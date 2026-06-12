# Research: sources/llvm-project/mlir/test/python/dialects/shape.py

## Purpose

`shape.py` validates the Python binding for constructing a constant shape operation and embedding it in a function body.

## Important APIs/Data Structures

The test uses `shape.ConstShapeOp`, `func.FuncOp.from_py_func`, `RankedTensorType`, `IntegerType`, `Location.unknown()`, `Module.create()`, and a NumPy array used as the shape payload.

## Control Flow

`run` creates a module and insertion point, then `testConstShape` defines a function returning a statically shaped tensor value. Inside the function it creates a shape constant and returns it; printing the module exposes the generated `shape.const_shape` operation.

## Dependencies

Dependencies are `mlir.ir`, `numpy`, `mlir.dialects.func`, and `mlir.dialects.shape`.

## Integration Points

The file connects NumPy-backed Python values to MLIR shape dialect construction and checks that generated function wrappers can contain shape operations.

## Risks

The binding depends on NumPy element conversion and on exact type inference for shape constants. Changes in printed dense-array syntax or function wrapper emission can break the test even when semantics still work.

## Test/Build Signals

The file runs with `%PYTHON` and `FileCheck`; the `CHECK-LABEL` and `CHECK` lines verify `shape.const_shape` appears with the expected values and function context.
