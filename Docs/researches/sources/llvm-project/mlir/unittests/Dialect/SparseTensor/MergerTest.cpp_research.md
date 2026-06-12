# Research: sources/llvm-project/mlir/unittests/Dialect/SparseTensor/MergerTest.cpp

## Purpose
This file tests the sparse tensor sparsifier `Merger`, especially construction and optimization of lattice sets for elementwise tensor expressions. It exercises conjunction-like operations, disjunction-like operations, comparisons, dense inputs, undefined levels, and sparse-output synthetic tensor behavior.

## Important APIs/Data Structures
The core API is `mlir::sparse_tensor::Merger`, including `addTensorExp`, `addExp`, `buildLattices`, `optimizeSet`, `setLevelAndType`, `lat`, and `set`. Helper structures include `Match`, a recursive expression pattern matcher, `BitVector` loop/tensor encodings, and typed IDs such as `TensorId`, `LoopId`, `ExprId`, and `LatSetId`.

## Control Flow
Parameterized fixtures create fixed tensor/loop configurations and set each tensor level format. Macro-generated tests build expression trees, call `buildLattices`, assert lattice-point counts, match expressions and bitvectors, then call `optimizeSet` and assert simplified bitvectors.

## Dependencies
The file depends on `mlir/Dialect/SparseTensor/Utils/Merger.h`, LLVM `BitVector` through merger-facing APIs, and gtest/gmock. Test parameters use `LevelFormat::Dense`, `Batch`, `Compressed`, and `Undef`.

## Integration Points
The tests pin the contract between sparsification expression semantics and generated lattice points. They also document how dense-like levels are removed or preserved during optimization and how sparse outputs use the synthetic tensor ID.

## Risks
Heavy macro expansion creates many test cases but makes individual failures harder to localize. The expression comparator only handles the kinds used by these tests and intentionally aborts for unsupported categories.

## Test/Build Signals
Passing tests signal stable lattice construction for sparse algebra and correct optimization of dense/undef/synthetic loop bits across common binary tensor operations.
