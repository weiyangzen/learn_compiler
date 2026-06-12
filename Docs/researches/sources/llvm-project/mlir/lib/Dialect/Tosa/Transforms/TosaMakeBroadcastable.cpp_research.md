# Research: sources/llvm-project/mlir/lib/Dialect/Tosa/Transforms/TosaMakeBroadcastable.cpp

## Purpose
Implements a pass that inserts `tosa.reshape` operations so operands of rank-mismatched TOSA elementwise and select operations become rank-aligned for broadcasting.

## Important APIs/data structures
- `reshapeLowerToHigher` is the shared helper that calls `EqualizeRanks` and verifies output-rank consistency.
- `ConvertTosaOp` is a templated rewrite for binary elementwise ops.
- Specialized rewrites handle `tosa.mul`, `tosa.arithmetic_right_shift`, and `tosa.select`.

## Control Flow
Each rewrite checks for ranked output tensors, attempts rank equalization, then rebuilds the original op with reshaped operands and preserved extra parameters. `SelectOp` performs pairwise equalization across predicate, true value, and false value, then verifies all final ranks match the output rank.

## Dependencies
Depends on TOSA ops, TOSA conversion utilities, generated pass declarations, `func::FuncOp`, and the greedy rewrite driver. `EqualizeRanks` is implemented in `ConversionUtils.cpp`.

## Integration Points
Used before lowering or validation steps that require explicit same-rank operands. It rewrites a broad set of binary and ternary TOSA elementwise operations.

## Risks
The pass ignores the result of `applyPatternsGreedily`, so unexpected rewrite failures do not fail the pass. It only handles ranked tensors and rank alignment, not full broadcast legality. Select equalization mutates operands across pairwise calls and relies on final rank checks to catch inconsistent outcomes.

## Test/build signals
Tests should exercise lower-rank left and right operands, scalar-like rank-zero tensors, select with three ranks, output-rank mismatch failure, and special extra operands for `mul` and `arithmetic_right_shift`.
