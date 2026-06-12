# Research: sources/llvm-project/polly/lib/External/isl/imath/examples/pi.c

## Purpose
`pi.c` computes digits of pi using imath integer arithmetic and Machin's formula.

## Important APIs/data structures
It uses global `g_radix`, a fixed output buffer `g_buf`, `mpz_t` integer values, and helper `arctan`. Imath APIs include exponentiation by value, multiplication/division by small values, add/subtract, zeroing, comparison, string conversion, and clearing.

## Control flow
`main` validates requested digit count and optional radix, initializes two sums, computes `16*atan(1/5)` and `4*atan(1/239)` at scaled integer precision, subtracts them to get pi, prints with a decimal/radix point after the first digit, reports elapsed CPU time, and clears state. `arctan` computes a scaled alternating series until the term becomes zero.

## Dependencies
It depends on standard C time/I/O and `imath.h`.

## Integration points
Built as an imath example and used by the Makefile's `test` target as one build artifact. It is not integrated with Polly itself.

## Risks
The fixed 4096-byte output buffer limits requested digits despite `MP_DIGIT_MAX` checks. The series assumes `x <= sqrt(MP_SMALL_MAX)`, satisfied by hardcoded values. This is demonstration code, not a high-performance pi implementation.

## Test/build signals
Tests should request small known digit counts in base 10 and another radix, reject zero/invalid radices, and ensure the program builds and runs under the imath Makefile.
