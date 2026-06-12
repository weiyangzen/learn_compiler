# Research: sources/llvm-project/polly/lib/External/isl/imath/imath.c

## Purpose
`imath.c` is the core arbitrary-precision signed integer implementation. It provides allocation, arithmetic, division, modular arithmetic, GCD, roots, integer/string/binary conversions, and error string handling for the public API declared in `imath.h`.

## Important APIs and Data Structures
The central structure is `mpz_t`, with inline/single-digit storage, a digit pointer, allocation count, used digit count, and sign. Public APIs include `mp_int_init*`, `mp_int_copy`, `mp_int_swap`, `mp_int_add/sub/mul/sqr/div/mod`, exponentiation, modular exponentiation, inverse, GCD/EGCD/LCM, roots, comparisons, scalar conversions, string parsing/formatting, and binary conversion. Internal helpers include `s_pad`, `s_uadd`, `s_usub`, `s_kmul`, `s_umul`, `s_ksqr`, `s_udiv_knuth`, `s_brmu`, `s_reduce`, and `s_embar`.

## Control Flow
Initialization starts with in-struct one-digit storage and grows through `s_pad`. Signed addition and subtraction dispatch to unsigned add/subtract based on operand signs. Multiplication and squaring use schoolbook arithmetic below a configurable threshold and Karatsuba-style recursion above it. Division handles zero, small comparisons, powers of two, single-digit division, and otherwise Knuth-style normalized multi-digit division. Modular exponentiation computes a Barrett reduction constant and then performs square-and-multiply with repeated Barrett reductions. GCD and EGCD use binary GCD variants. String and binary conversions build or consume values through repeated digit multiply/add, division, shifts, and two's-complement transforms.

## Dependencies
This file includes only `imath.h` plus standard assert, ctype, stdlib, and string headers. It is the dependency root for most other listed files.

## Integration Points
`imrat.c` builds rational arithmetic on these primitives. `iprime.c` uses division and modular exponentiation. `rsamath.c` uses binary conversion and modular exponentiation. `gmp_compat.c`, `imdrover.c`, examples, and tests exercise nearly every public API.

## Risks
The code relies heavily on asserts for internal invariants and some allocation expectations. `s_fake` notes incorrect behavior for `MP_SMALL_MIN`. Several public APIs assert preconditions such as non-null pointers, valid radices, nonnegative powers, and distinct quotient/remainder outputs. `mp_int_read_binary` temporarily mutates caller buffers for negative two's-complement inputs before restoring them. The arithmetic is not constant-time, so cryptographic callers should not assume side-channel resistance.

## Test and Build Signals
Coverage comes from `imtest.c` plus `.tc` vectors through `imdrover.c`, `tests/bintest.c`, `tests/bug-swap.c`, and the generated GMP compatibility tests. Build requires correct `mp_digit`/`mp_word` configuration, optionally controlled by `USE_32BIT_WORDS`, and links as the foundational imath object.
