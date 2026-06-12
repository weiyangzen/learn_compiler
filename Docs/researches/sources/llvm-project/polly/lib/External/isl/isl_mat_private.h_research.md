# Research: sources/llvm-project/polly/lib/External/isl/isl_mat_private.h

## Purpose
Declares the private representation and internal helpers for `isl_mat`, exposing matrix internals to ISL implementation files that need direct row/block access.

## Important APIs/Data Structures
Important data is `struct isl_mat`, including `ref`, `ctx`, `flags`, `n_row`, `n_col`, `row`, `max_col`, and `block`. It declares private helpers for hashing, zero/dup/COW allocation, borrowed submatrices, sub-copy/sub-neg/sub-transform, diagonal construction, reverse Gaussian elimination, scaling, row extraction, lexicographic sign normalization, identity checks, row gcd, column operations, and raw element access.

Observed local symbols/macros: ISL_MAT_PRIVATE_H, isl_mat, ISL_MAT_BORROWED, isl_mat_get_hash, isl_mat_zero, isl_mat_dup, isl_mat_cow, isl_mat_sub_alloc, isl_mat_sub_alloc6, isl_mat_sub_copy, isl_mat_sub_neg, isl_mat_sub_transform, isl_mat_diag, isl_mat_reverse_gauss, isl_mat_scale, isl_mat_scale_down_row, isl_mat_get_row, isl_mat_lexnonneg_rows.

## Control Flow
The header has no runtime control flow, but it fixes the storage contract used by `isl_mat.c`: rows are pointer views into a contiguous `isl_blk` unless `ISL_MAT_BORROWED` marks an externally owned view. Consumers can call private helpers only if they preserve this ownership model.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl/mat.h, isl_blk.h.

## Integration Points
It integrates with public `isl/mat.h`, `isl_blk.h`, and implementation units such as `isl_mat.c` and `isl_morph.c` that need matrix internals or private constructors.

## Risks
The main risk is that exposing internals makes ABI/layout changes broad in blast radius. Any new field or flag must be kept consistent with allocation, duplication, borrowed views, and free logic.

## Test/Build Signals
Build signal is successful compilation of all ISL files that include this private header. Tests should indirectly validate all declared operations through matrix, morph, and set preimage behavior.
