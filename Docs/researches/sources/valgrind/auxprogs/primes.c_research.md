# Research: sources/valgrind/auxprogs/primes.c

## Purpose
`primes.c` is a tiny CPU exercise that prints prime numbers between 79000 and 80999. It is useful as a simple deterministic workload for Valgrind runs.

## Important APIs/Data Structures
- `isprime(int n)` computes primality by trial division up to `sqrt(n)+1`.
- `main()` loops over the fixed integer interval and prints primes separated by spaces.

## Control Flow
For each integer in `[79000, 81000)`, `main()` calls `isprime()`. `isprime()` computes an integer square-root bound using `sqrt()`, tests divisibility from 2 through that bound plus one, and returns 0 or 1. Prime values are printed immediately and stdout is flushed after each print.

## Dependencies
It depends on libc `stdio` and libm `sqrt`, so builds generally need `-lm`. There are no Valgrind-specific headers.

## Integration Points
As an auxprog, it can serve as a lightweight target for profiling, tracing, or smoke testing Valgrind tool behavior without complex setup.

## Risks
- The algorithm is intentionally naive and not suitable as a performance benchmark beyond simple deterministic work.
- The `sqrt()` return is truncated to `int`; the `+1` loop margin compensates for rounding concerns.
- No newline is printed at the end.

## Test/Build Signals
Build with a C compiler and libm, then run natively and under Valgrind. The expected signal is identical prime output and zero runtime errors.
