# Research: sources/llvm-project/mlir/test/python/dialects/linalg/opdsl/emit_fill.py

## Purpose
This test validates OpDSL emission for fill-like operations across rank-zero and ranked tensor cases. It confirms scalar and rank-zero tensor inputs map correctly to output iteration spaces.

## Important APIs/data structures
The source defines `fill_poly` with `ScalarDef(T1)` and `fill_rank_zero_poly` with `TensorDef(T1)`. It uses `TensorDef(U, output=True)`, `TypeFn.cast_signed`, `O[None]`, `I[None]`, `RankedTensorType`, and `func.FuncOp.from_py_func`.

## Control flow
After declaring the two structured ops, the file builds a module with three functions: scalar-to-0D fill, scalar-to-2D fill, and rank-zero-tensor-to-3D fill. Each function calls the DSL op with `outs=[init_result]`, then the module is printed.

## Dependencies
Dependencies are MLIR IR, builtin/func/linalg dialects, and `mlir.dialects.linalg.opdsl.lang`.

## Integration points
The test checks the emitter integration between rank inference, affine map generation, and linalg generic iterator construction. It is especially focused on `None` indexing for scalar/rank-zero operands.

## Risks
Rank-zero handling is a common edge case. Any change in how scalar operands are modeled, how zero-rank affine maps print, or how output rank drives iterator discovery can break this test.

## Test/build signals
The lit command is `%PYTHON %s | FileCheck %s`. Passing output includes affine maps `() -> ()`, `(d0, d1) -> ()`, ranked identity maps, empty iterator lists for 0D, and parallel iterators for ranked outputs.
