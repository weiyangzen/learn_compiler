# Research: sources/llvm-project/mlir/lib/Dialect/Arith/Transforms/UnsignedWhenEquivalent.cpp

## Purpose
This file implements a pass that replaces signed Arith operations with unsigned equivalents when integer range analysis proves all relevant values are non-negative.

## Important APIs/data structures
The pass is `ArithUnsignedWhenEquivalentPass`. Key helpers are `isCmpIConvertable`, `toUnsignedPred`, `ConvertOpToUnsigned`, and `ConvertCmpIToUnsigned`. It uses `DataFlowSolver`, `SparseConstantPropagation`, `DeadCodeAnalysis`, `IntegerRangeAnalysis`, and `staticallyNonNegative`.

## Control Flow
The pass loads data-flow analyses, initializes the solver, creates a listener to erase solver state for erased operations, populates patterns, and applies them with `walkAndApplyPatterns`. Generic conversion patterns check that the entire operation is statically non-negative and replace signed ops with unsigned ops while preserving operands, result types, and attributes. The comparison pattern separately checks signed comparison predicates and converts them to unsigned predicates when both operands are non-negative.

## Dependencies
Dependencies include MLIR data-flow analyses, Arith pass declarations, Arith IR, pattern matching, and walk-based pattern rewriting.

## Integration Points
`populateUnsignedWhenEquivalentPatterns` exposes the rewrite set for `DivSI`, `CeilDivSI`, `FloorDivSI`, `RemSI`, signed min/max, `ExtSI`, and signed `cmpi` predicates.

## Risks
The TODO notes that `IntegerRangeAnalysis` assumes 64-bit index, which may make index-related transformations questionable on 32-bit index targets. The transformation depends on range precision; missed proofs leave ops unchanged.

## Test/build signals
Built in `MLIRArithTransforms`. Tests should verify signed-to-unsigned rewrites for proven non-negative operands and negative tests for possibly negative ranges, especially for comparisons and index-typed values.
