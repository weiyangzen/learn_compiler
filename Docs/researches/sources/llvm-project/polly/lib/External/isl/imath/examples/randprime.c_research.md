# Research: sources/llvm-project/polly/lib/External/isl/imath/examples/randprime.c

## Purpose
`randprime.c` generates a random probable prime, optionally a strong-prime-style value where a related number is also prime, using imath primality routines.

## Important APIs/data structures
It defines helper functions `randomize`, `mp_int_randomize`, `find_prime`, and `find_strong_prime`, with function pointer type `find_f`. It uses `mpz_t`, `mp_result`, random byte buffers, `/dev/random`, and imath APIs for reading unsigned bytes, parity, add, copy, multiply by powers of two, and primality testing.

## Control flow
`main` parses `-s`, bit count, and optional output file, rounds odd bit counts up, randomizes a seed with the requested significant bits and low bit set, finds a probable prime using the selected strategy while printing progress to stderr, converts the result to decimal, writes it, closes the file, and clears state. Strong-prime mode repeatedly finds a prime seed, tests `2*seed+1`, and copies it back on success.

## Dependencies
It depends on POSIX `getopt`, `unistd`, `/dev/random`, standard file I/O, and imath prime support.

## Integration points
This is an imath example built by the upstream Makefile, not used by Polly. It demonstrates APIs that are compiled into bundled imath.

## Risks
`/dev/random` can block and is Unix-specific. The program returns zero even if some internal prime-finding errors are not propagated through `main`'s final return path. This is example code and should not be treated as a modern cryptographic prime generator.

## Test/build signals
Tests can use small bit sizes, output-file creation, and `-s` mode, but deterministic testing is hard due to randomness. Build requires POSIX headers.
