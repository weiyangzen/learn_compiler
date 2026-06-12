# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/RaiseMemrefDialect.cpp

## Purpose
This file implements a pass that raises `memref.load` and `memref.store` operations to `affine.load` and `affine.store` when their indices can be represented as affine expressions.

## Important APIs/data structures
Important helpers are `findInListOrAdd`, `toAffineExpr`, and `computeAffineMapAndArgs`. `toAffineExpr` recursively converts constants, `arith.addi`, and affine-compatible `arith.muli` values into `AffineExpr`s while collecting affine dims and symbols. `RaiseMemrefDialect` is the pass wrapper.

## Control Flow
The pass walks all operations in the current function. For each `memref::StoreOp` or `memref::LoadOp`, it tries to compute an affine map and operand list from the access indices. Constants become affine constants; add and valid multiply expressions are recursively converted; valid symbols are preferred over dims when adding SSA values to operands. On success, the memref op is replaced with the corresponding affine op using the computed map and arguments. On failure, the op is left unchanged and a debug message can be emitted.

## Dependencies
The file depends on affine analysis utilities for dim/symbol validity, affine transform declarations, affine utils, func ops, memref IR, affine expressions, IR matchers, pass infrastructure, casting, and debug logging.

## Integration Points
`createRaiseMemrefToAffine` exposes the pass for `func::FuncOp`. It is useful before affine transformations that require affine load/store operations but are applied to IR that still uses generic memref loads/stores.

## Risks
The conversion only recognizes constants, addition, and multiplication where at least one side is symbolic or constant; non-affine arithmetic is rejected. Recursion depth is assumed manageable. The helper prefers classifying values as symbols before dims, which affects map shape but should remain valid. Unsupported loads/stores are silently retained.

## Test/build signals
Tests should cover constant indices, dim and symbol operands, nested add/mul expressions, non-affine multiply rejection, invalid dim/symbol values, load and store replacement, and unchanged unsupported ops. Build signals require affine utilities, memref dialect, arith ops, and func pass support.
