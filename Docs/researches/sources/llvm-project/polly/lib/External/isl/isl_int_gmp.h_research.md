# Research: sources/llvm-project/polly/lib/External/isl/isl_int_gmp.h

## Purpose
`isl_int_gmp.h` maps isl's `isl_int` abstraction onto GMP `mpz_t`. It provides the macro layer used by isl algorithms when the build selects GMP as the multiprecision backend.

## Important APIs/Data Structures
- `typedef mpz_t isl_int`.
- Initialization/lifetime maps to `mpz_init` and `mpz_clear`.
- Arithmetic maps to GMP operations such as `mpz_add`, `mpz_sub`, `mpz_mul`, `mpz_gcd`, `mpz_lcm`, exact/truncating/ceiling/floor division, and comparison helpers.
- Declares `uint32_t isl_gmp_hash(mpz_t v, uint32_t hash)` and maps `isl_int_hash` to it.
- `isl_int_free_str` frees GMP-allocated strings through `mp_get_memory_functions`.

## Control Flow
- This header is entirely macro adaptation except for declarations. Callers invoke `isl_int_*` macros and compile directly to GMP calls.
- String conversion uses `mpz_get_str(0, 10, r)`, so ownership is transferred to the caller and later released through GMP's configured free function.

## Dependencies
- Requires `<gmp.h>` and compatible GMP memory function declarations.
- Depends on consumers including `string.h` before `isl_int_free_str` is used, which `isl_int.h` does.

## Integration Points
- Selected by `isl_int.h` when `USE_GMP_FOR_MP` is set.
- Used by all integer-heavy components such as constraint manipulation, parser numeric tokens, local-space div matrices, and LP optimization.

## Risks
- GMP `mpz_t` is an array type; macros must be used exactly as expected by existing isl conventions.
- `isl_int_free_str` must match the allocator used by GMP, especially in builds that override GMP memory functions.
- Differences between GMP and IMath division/conversion semantics must remain hidden behind this macro layer.

## Test/Build Signals
- A GMP-backed build should compile every isl unit using `isl_int`.
- Tests should cover string allocation/freeing, hashing, signed and unsigned fits/getters, floor/ceil/trunc division, and divisibility behavior.
