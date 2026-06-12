# Research: sources/llvm-project/polly/lib/External/isl/include/isl/val_gmp.h

## Purpose

`val_gmp.h` exposes interoperability between `isl_val` and GMP integer/rational storage. It lets clients construct isl values from `mpz_t` numerators/denominators and extract exact numerator or denominator data back into GMP objects.

## Important APIs and Data Structures

- `isl_val_int_from_gmp(isl_ctx *ctx, mpz_t z)` constructs an integer isl value from a GMP integer.
- `isl_val_from_gmp(isl_ctx *ctx, const mpz_t n, const mpz_t d)` constructs a rational isl value from GMP numerator and denominator.
- `isl_val_get_num_gmp` and `isl_val_get_den_gmp` write the exact numerator or denominator of an isl value into caller-provided `mpz_t` storage.
- The data structures are `isl_val`, `isl_ctx`, and GMP `mpz_t` values.

## Control Flow

Clients initialize GMP objects, pass them into construction or extraction APIs, and retain responsibility for GMP object lifetime. isl returns or consumes only `isl_val` handles; GMP outputs are written into objects allocated by the caller.

## Dependencies

The header includes `<gmp.h>` and `isl/val_type.h`. It also relies on isl ownership annotations and C++ linkage guards. The implementation and any consumers must link against GMP-compatible isl builds.

## Integration Points

This is the exact-arithmetic bridge for clients that already use GMP or need arbitrary-precision integer transport without string conversion. It complements `val.h` chunk/string/native-integer APIs and is relevant to tools embedding isl in number-theoretic or compiler analyses.

## Risks

GMP object initialization and clearing remain the caller's responsibility. Denominator zero or non-normalized rational inputs must be handled by implementation-side validation. Native builds without GMP support or with incompatible GMP linkage will fail at compile/link time. Extracting NaN or infinity into `mpz_t` is semantically risky and must be checked by callers.

## Test and Build Signals

Build signals include successful inclusion with GMP headers and linking against GMP-enabled isl. Runtime signals include exact round trips for large positive and negative integers, rational numerator/denominator extraction, normalization behavior, and graceful handling or rejection of special/non-rational values.
