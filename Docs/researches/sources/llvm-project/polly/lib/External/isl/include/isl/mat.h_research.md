# Research: sources/llvm-project/polly/lib/External/isl/include/isl/mat.h

## Purpose
`mat.h` declares the matrix API used by isl's integer linear algebra routines. It exposes allocation, element access, row/column transformations, products, normal forms, kernels, bases, concatenation, equality/rank queries, and debug output.

## Important APIs/Data Structures
The main opaque type is `isl_mat`. Core APIs include `isl_mat_alloc`, `extend`, `identity`, `copy`, `free`, row/column count queries, value get/set, row/column swaps, vector/matrix products, inverse products, direct sums, diagonal composition, Hermite form (`isl_mat_left_hermite`), linear-to-affine conversion, transpose, right inverse/kernel, normalization, row/column insertion/drop/move, zero row/column insertion, unimodular completion, row-basis routines, concatenation, equality, independence, rank, and internal printing.

## Control Flow
Callers allocate or receive a matrix, manipulate it through consuming transformation calls, and pass it to higher-level set/map construction or analysis APIs. Some routines return auxiliary matrices through output parameters, such as the `U` and `Q` matrices from left Hermite computation.

## Dependencies
It includes `stdio.h`, `isl/ctx.h`, `isl/vec.h`, and `isl/val_type.h`. The API relies on `isl_vec`, `isl_val`, `isl_ctx`, `isl_size`, and isl ownership annotations.

## Integration Points
`set.h` uses matrices for equality and inequality matrix extraction and construction. Map/set algorithms can use matrices for hulls, bases, kernels, and affine transformations. Matrix-vector products connect to `vec.h`.

## Risks
Matrix dimensions must be compatible for products, inverse products, direct sums, and concatenation. Integer linear algebra routines can fail for singular matrices or incompatible ranks. In-place-looking routines still follow isl ownership transfer conventions, so callers must not reuse consumed pointers.

## Test/Build Signals
Tests should cover allocation dimensions, element mutation, matrix products, transpose, Hermite/kernel/basis operations, row/column insert/drop/move, rank, equality, and invalid dimension handling. Build signals include successful compilation with `set.h` and `map.h`, which include `mat.h`.
