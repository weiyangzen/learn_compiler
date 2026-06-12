# Research: sources/llvm-project/polly/lib/External/isl/isl_test_imath.c

## Purpose
This C test validates assumptions isl makes about the IMath backend used by `isl_int`. It checks type sizes, numeric limits, and internal digit layout for small representative values.

## Important APIs/Data Structures
The test uses IMath types and functions: `mp_small`, `mp_usmall`, `mp_digit`, `mpz_t`, `mp_result`, `mp_int_init_value`, `mp_int_set_value`, `mp_int_mul_pow2`, and `mp_int_clear`. It directly inspects `mpz_t` fields such as `alloc`, `used`, `sign`, and `digits`.

## Control Flow
`main` calls `test_imath_internals`. That function checks signed and unsigned small type compatibility with `long`/`unsigned long`, initializes a value, assigns `-1` and `1`, shifts left by one digit width, and asserts expected representation at each step.

## Dependencies
It depends on `isl_imath.h`, `limits.h`, and `assert.h`. The test defines `ULONG_MIN` because IMath expects that constant even though standard `limits.h` does not provide it.

## Integration Points
This file guards the implicit contract between isl’s integer abstraction and IMath internals. It is important for builds that use IMath instead of another multiprecision backend.

## Risks
The test intentionally relies on IMath internal struct fields, so upstream IMath representation changes may break it even if public arithmetic still works. It only checks a small number of values and one power-of-two digit expansion.

## Test/Build Signals
A passing run exits zero. Any broken backend assumption trips an `assert`, making failures immediate and local to the checked invariant.
