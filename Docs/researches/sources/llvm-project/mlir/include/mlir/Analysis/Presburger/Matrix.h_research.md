# Research: sources/llvm-project/mlir/include/mlir/Analysis/Presburger/Matrix.h

## Purpose
`Matrix.h` defines the Presburger subsystem's resizable row-major matrix abstraction. It supports integer matrices over `DynamicAPInt` and rational matrices over `Fraction`, plus algebraic operations needed by constraint solving, normal forms, and lattice algorithms.

## Important APIs/Data Structures
`Matrix<T>` is only valid for `DynamicAPInt` and `Fraction`. It stores `nRows`, `nColumns`, `nReservedColumns`, and a row-major `SmallVector<T, 16>` where reserved-but-unused columns are zero. APIs include element access, equality, row/column swaps, reservation, row refs, row setting, insertion/removal of rows and columns, row/column arithmetic, negation, vector multiplication, resizing, appending rows, transposition, submatrix extraction, bitset splitting, printing, consistency checks, column moves, and matrix post-multiplication.

`IntMatrix` adds identity creation, Hermite normal form, Smith normal form, row normalization by GCD, determinant with integer adjugate-style inverse, and conversion to `FracMatrix`. `FracMatrix` adds identity creation, determinant/inverse, Gram-Schmidt, LLL reduction, row normalization to integer matrix, and assertion-checked conversion to `IntMatrix`.

## Control Flow
Most base operations mutate the matrix while preserving reserved-column invariants. Horizontal growth can reallocate or rearrange row-major storage; vertical growth is cheaper. Normal-form and determinant routines are declared here and implemented elsewhere, using row/column arithmetic to produce canonical or reduced matrices.

## Dependencies
The header depends on `Fraction.h`, LLVM `ArrayRef`, `MutableArrayRef`, `SmallVector`, and `raw_ostream`. It uses extern template declarations for the two supported element types, meaning implementations are provided in the corresponding source file.

## Integration Points
`IntMatrix` is used by `IntegerRelation` constraint storage, cone V-representations, linear transforms, affine function output matrices, and Presburger space algorithms. `FracMatrix` supports rational lexicographic optimization, Barvinok parametric points, Gram-Schmidt, LLL, and normalized inequality conversion.

## Risks
The base template is explicitly limited to two types; other instantiations fail. Bounds and dimension errors are mostly assertion-based. Accessors returning row refs can be invalidated by resizing. Some comments contain minor wording mistakes around rows/columns, so callers should rely on signatures and examples. Determinant and normal-form routines can be cubic or heavier and may be expensive on large matrices.

## Test/Build Signals
Tests should cover storage invariants after resize/insert/remove/move, reserved-column zeroing, row and column arithmetic, vector and matrix multiplication, integer row normalization, determinant/inverse behavior for singular and nonsingular matrices, Hermite/Smith normal forms, fraction determinant, Gram-Schmidt, LLL, and conversions between integer and rational matrices.
