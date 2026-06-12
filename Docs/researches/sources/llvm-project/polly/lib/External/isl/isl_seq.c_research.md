# Research: sources/llvm-project/polly/lib/External/isl/isl_seq.c

## Purpose
This file implements low-level operations on contiguous arrays of `isl_int`. These helpers are used throughout isl for coefficient vectors, affine expressions, constraints, and hashable integer sequences.

## Important APIs and Data Structures
The file operates on raw `isl_int *` buffers and lengths. It implements initialization-style operations (`isl_seq_clr`, `isl_seq_set`, `isl_seq_set_si`, `isl_seq_cpy`), arithmetic transforms (`isl_seq_neg`, `isl_seq_sub`, `isl_seq_addmul`, `isl_seq_submul`, `isl_seq_scale`, `isl_seq_scale_down`, division helpers), linear combination and elimination (`isl_seq_combine`, `isl_seq_elim`), queries (`isl_seq_eq`, `isl_seq_cmp`, `isl_seq_is_neg`, nonzero searches), reductions (`isl_seq_abs_max`, `isl_seq_gcd`, `isl_seq_lcm`, `isl_seq_inner_product`), normalization, substitution, hashing, and debug dumping.

## Control Flow
Most functions are straight loops over `len`. `isl_seq_combine` has an in-place fast path for `dst == src1` with multiplier one, otherwise it uses a temporary `isl_int`. `isl_seq_elim` computes gcd-scaled coefficients so `dst[pos]` becomes zero while optionally updating a multiplier. `isl_seq_substitute` updates an affine expression by replacing one variable with another affine expression and scaling the denominator.

## Dependencies
The implementation includes `isl_ctx_private.h` for context scratch storage such as `normalize_gcd` and `isl_seq.h` for declarations. It relies heavily on the `isl_int_*` arithmetic abstraction and hash helpers available through included isl headers.

## Integration Points
Sequence helpers are foundational for constraint manipulation and affine algebra. The normalization and elimination routines are especially tied to row operations in matrix and basic set/map code. Hash helpers feed hash-table keys for coefficient vectors.

## Risks
Callers must provide initialized `isl_int` elements and valid lengths; the functions do not allocate or bounds-check buffers. In-place use is only explicitly handled for certain operations. Division helpers assume divisibility or a meaningful floor/ceil division mode. `isl_seq_last_non_zero` uses a signed loop index initialized from an unsigned length, so callers should avoid lengths outside `int` range.

## Test/Build Signals
Build success requires `isl_int` macro/function compatibility. Behavioral signals include isl tests that normalize constraints, eliminate coefficients, compare affine rows, substitute affine expressions, and hash integer vectors consistently.
