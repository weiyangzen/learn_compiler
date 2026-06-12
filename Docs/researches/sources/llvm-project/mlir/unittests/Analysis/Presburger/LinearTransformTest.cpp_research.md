# Research: sources/llvm-project/mlir/unittests/Analysis/Presburger/LinearTransformTest.cpp

## Purpose
This file tests `LinearTransform::makeTransformToColumnEchelon`, ensuring that integer matrices can be transformed into column echelon form while reporting the correct rank. It focuses on small signed matrices where rows are either dependent or independent.

## Important APIs/Data Structures
The central APIs are `LinearTransform`, `IntMatrix`, `DynamicAPInt`, and `preMultiplyWithRow`. The helper `testColumnEchelonForm` checks both the returned rank and the structural invariant that non-zero entries do not appear beyond the next allowed pivot column.

## Control Flow
The helper invokes `makeTransformToColumnEchelon`, then applies the returned transform to every row of the original matrix. It scans columns to ensure the transformed row shape matches column echelon expectations and updates the pivot boundary. The single gtest case feeds rank-one and rank-two two-by-two examples with different sign patterns.

## Dependencies
The file depends only on `mlir/Analysis/Presburger/LinearTransform.h`, gtest, and gmock. It indirectly depends on Presburger matrix arithmetic and arbitrary-precision integer storage.

## Integration Points
Column echelon transforms support Presburger algorithms that need rank information and normalized linear systems. This test catches regressions in low-level matrix transformations used by constraint simplification and integer relation operations.

## Risks
The examples are intentionally small, so they validate core invariants but do not stress larger rectangular matrices or degenerate all-zero cases. A likely local risk is copy-paste fixture mistakes because many matrices differ only by signs.

## Test/Build Signals
The build signal is the `LinearTransformTest.transformToColumnEchelonTest` gtest passing inside the Presburger unittest executable. Failures generally indicate incorrect rank computation or an invalid transform result.
