# Research: sources/llvm-project/polly/lib/External/isl/isl_gmp.c

## Purpose

`isl_gmp.c` provides GMP-backed integer hashing for isl when `isl_int` is implemented with GMP `mpz_t`.

## Important APIs and Data Structures

- `isl_gmp_hash(mpz_t v, uint32_t hash)` mixes a GMP integer into an existing isl hash value.
- It reads GMP internals `_mp_size` and `_mp_d` from `mpz_t`.
- It uses `isl_hash_byte()` through `isl_int.h`/hash infrastructure.

## Control Flow

The function checks the signed limb count. For negative values it first mixes byte `0xFF` to distinguish sign, then iterates over the absolute number of limbs as raw bytes and feeds each byte into the hash accumulator.

## Dependencies

The file includes `isl_int.h`, which provides the active integer backend declarations and hash byte macro/function. It depends on GMP layout conventions exposed by `mpz_t`.

## Integration Points

This backend supports hash calculation for isl integer-valued structures such as coefficients, constraints, and values when compiled against GMP. Higher-level hash routines call it through integer abstraction macros.

## Risks

Hashing raw limb bytes is backend- and representation-dependent, so hashes should not be treated as stable serialized values across architectures or integer backends. Reading GMP internals is fast but tightly coupled to GMP's public struct layout.

## Test and Build Signals

Build signals require GMP-backed `isl_int` compilation. Test signals include equal integers hashing identically, negative and positive forms hashing differently, zero hashing consistently, and hash table behavior remaining correct for large multi-limb values.
