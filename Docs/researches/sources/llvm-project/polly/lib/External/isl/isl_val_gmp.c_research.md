# Research: sources/llvm-project/polly/lib/External/isl/isl_val_gmp.c

## Purpose

`isl_val_gmp.c` implements GMP-specific conversion and chunk import/export helpers for `isl_val` when isl is built with GMP-backed multiprecision integers.

## Important APIs and Data Structures

- `isl_val_int_from_gmp()` creates an integer `isl_val` from an `mpz_t`.
- `isl_val_from_gmp()` creates and normalizes a rational `isl_val` from numerator and denominator `mpz_t` values.
- `isl_val_get_num_gmp()` and `isl_val_get_den_gmp()` extract rational numerator and denominator into `mpz_t`.
- `isl_val_int_from_chunks()`, `isl_val_n_abs_num_chunks()`, and `isl_val_get_abs_num_chunks()` support little-endian chunk import/export of absolute numerator values.

## Control Flow

Construction allocates an `isl_val`, copies GMP integers into `v->n` and `v->d`, and normalizes rationals when needed. Extraction first checks that the value is rational, then copies the internal numerator or denominator. Chunk import uses `mpz_import()` to build the numerator and sets denominator to one. Chunk export uses `mpz_sizeinbase()` for sizing and `mpz_export()` for data, with an explicit zero fill for the zero special case where GMP exports no chunks.

## Dependencies

The file includes `<string.h>`, public `isl/val_gmp.h`, and `isl_val_private.h`. It depends directly on GMP's `mpz_*` APIs through isl's integer representation in this build mode.

## Integration Points

This file is the bridge between isl values and external GMP users. It also provides the backend-specific implementation of chunk APIs declared for all integer backends.

## Risks

All extraction APIs require rational values; calling them on NaN or infinities reports invalid input. The chunk APIs operate only on the absolute numerator and assume callers allocate enough space based on `isl_val_n_abs_num_chunks()`. A zero value needs manual clearing because `mpz_export()` does not write output for zero.

## Test and Build Signals

Build signals require GMP headers and the GMP integer backend. Tests should import/export positive, negative, zero, and large values; verify rational normalization from GMP numerator/denominator pairs; and check invalid extraction from NaN/infinities.
