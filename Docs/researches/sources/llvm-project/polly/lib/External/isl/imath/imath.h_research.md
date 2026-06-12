# Research: sources/llvm-project/polly/lib/External/isl/imath/imath.h

## Purpose
`imath.h` is the public C API for arbitrary-precision integer arithmetic. It defines the integer object representation, result codes, sign constants, digit sizing, and all callable integer operations implemented by `imath.c`.

## Important APIs and Data Structures
The header defines `mp_sign`, `mp_size`, `mp_result`, `mp_small`, `mp_usmall`, `mp_digit`, `mp_word`, and `mpz_t`/`mp_int`. `mpz_t` stores `single`, `digits`, `alloc`, `used`, and `sign`. It exposes result constants such as `MP_OK`, `MP_MEMORY`, `MP_RANGE`, `MP_UNDEF`, `MP_TRUNC`, and sign constants `MP_NEG` and `MP_ZPOS`. API groups include configuration, lifecycle, arithmetic, division, modular exponentiation, number theory, comparisons, conversions, binary serialization, and error strings.

## Control Flow
The header has minimal runtime flow through inline helpers: field accessors, parity checks, `mp_int_mod_value`, and `mp_int_sqrt`. Most behavior is contractual through comments and implemented in `imath.c`.

## Dependencies
It depends on `<limits.h>`, `<stdbool.h>`, and `<stdint.h>`. C++ integration is handled with `extern "C"`.

## Integration Points
Every listed C file that manipulates imath integers includes this header directly or indirectly. It is also included by `imrat.h`, `iprime.h`, `rsamath.h`, and `gmp_compat.h`, making it the central ABI contract.

## Risks
Many contracts are documented as preconditions rather than checked return paths. Callers must honor valid radices, non-null pointers, initialized objects, and aliasing restrictions such as `q != r` for division. The compile-time digit size can change with `USE_32BIT_WORDS`, affecting ABI and performance characteristics.

## Test and Build Signals
The header is validated indirectly by all compiled examples and tests. ABI mismatches would surface quickly in the imath driver, RSA helpers, rational layer, and generated GMP compatibility build.
