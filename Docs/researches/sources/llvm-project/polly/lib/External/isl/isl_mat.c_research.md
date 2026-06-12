# Research: sources/llvm-project/polly/lib/External/isl/isl_mat.c

## Purpose
Implements the concrete integer matrix type used throughout ISL for affine transformations, Hermite-style normalization, vector products, row and column editing, basis extraction, and preimage transformations of sets.

## Important APIs/Data Structures
Key APIs include allocation/reference management (`isl_mat_alloc`, `isl_mat_copy`, `isl_mat_cow`, `isl_mat_free`), shape and element accessors, products with matrices and vectors, Hermite/Gaussian routines, row/column insertion and deletion, normalization, and basic-set/set preimage helpers. The underlying data structure is `struct isl_mat`: reference count, context, flags, logical row/column counts, row pointers, max column capacity, and a contiguous `isl_blk` of `isl_int` values.

Observed local symbols/macros: isl_mat_get_ctx, isl_mat_get_hash, isl_mat_alloc, isl_mat_extend, isl_mat_sub_alloc6, isl_mat_sub_alloc, isl_mat_sub_copy, isl_mat_sub_neg, isl_mat_copy, isl_mat_dup, isl_mat_cow, isl_mat_free, isl_mat_rows, isl_mat_cols, check_col, check_row, check_col_range, check_row_range.

## Control Flow
Control flow is mostly take/copy-on-write, validate ranges, perform row-wise `isl_seq` operations, then release consumed inputs. Allocation initializes row pointers over one contiguous block; borrowed submatrices use `ISL_MAT_BORROWED` and avoid freeing matrix storage. Algebraic routines build on smaller helpers: column Hermite form exchanges/subtracts/opposes columns, reverse Gaussian elimination chooses pivots from the end, products allocate a result then skip zero terms, and preimage functions transform equality, inequality, and div rows before clearing stale simplification flags.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl_ctx_private.h, isl_map_private.h, isl/space.h, isl_seq.h, isl_mat_private.h, isl_vec_private.h, isl_space_private.h, isl_val_private.h.

## Integration Points
This file integrates with `isl_vec`, `isl_basic_set`, `isl_set`, `isl_space`, `isl_val`, `isl_blk`, and `isl_seq`. `isl_morph.c` depends heavily on its affine mapping operations, while the broader ISL library uses it as the low-level matrix engine for compression and transformations.

## Risks
Risks are concentrated around reference ownership, borrowed submatrix lifetime, shape invariants after extending/dropping dimensions, integer normalization, and exact divisibility assumptions in affine direct sums and scaling. A malformed matrix shape can corrupt later space transformations rather than fail locally.

## Test/Build Signals
Useful build signals are successful compilation of `isl_mat.c` with GMP/isl integer macros and no warnings around duplicated prototypes or template annotations. Runtime tests should cover zero-size matrices, borrowed submatrices, COW paths, Hermite rank/basis computations, set preimages with more/fewer variables, row/column edits, and val-based element setters rejecting non-integers.
