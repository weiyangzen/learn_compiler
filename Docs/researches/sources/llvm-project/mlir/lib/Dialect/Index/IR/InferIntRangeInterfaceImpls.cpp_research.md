# Research: sources/llvm-project/mlir/lib/Dialect/Index/IR/InferIntRangeInterfaceImpls.cpp

## Purpose
Implements `InferIntRangeInterface` methods for Index dialect operations so integer range analysis can reason about index arithmetic despite target-dependent index width.

## Important APIs/data structures
Each Index op implements `inferResultRanges`. Helpers include `inferWithoutOverflowFlags`, `makeLikeDest`, and `inferIndexCast`. It uses `ConstantIntRanges`, `SetIntRangeFn`, `inferIndexOp`, `CmpMode`, `indexMinWidth`, and `indexMaxWidth`.

## Control Flow
Constants produce exact ranges. Arithmetic ops infer both 64-bit and truncated 32-bit behavior and union when needed through `inferIndexOp`. Signed/unsigned operations select the appropriate comparison mode. Casts extend, truncate, or union possible index-width casts. `CmpOp` compares 64-bit and 32-bit truth values and tightens to constant true/false only when they agree. `SizeOfOp` reports the range between supported index widths.

## Dependencies
Depends on Index ops, InferIntRange interface, and common integer range utility functions.

## Integration Points
Used by MLIR analyses and optimizations that query integer ranges for `index.*` ops, complementing the folder in `IndexOps.cpp`.

## Risks
Range precision is limited by the need to be correct for both 32-bit and 64-bit index targets. Cast and comparison inference must stay synchronized with fold semantics to avoid contradictory analysis.

## Test/build signals
Tests should cover constants, arithmetic, division/rem, min/max, shifts, bitwise ops, signed/unsigned casts, comparisons with differing 32/64-bit results, and `index.sizeof`.
