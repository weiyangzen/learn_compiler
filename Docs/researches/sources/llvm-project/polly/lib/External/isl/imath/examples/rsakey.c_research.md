# Research: sources/llvm-project/polly/lib/External/isl/imath/examples/rsakey.c

## Purpose
`rsakey.c` is a command-line RSA key generator example built on the local imath integer and primality APIs. It accepts a modulus bit count and optional public exponent, generates two probable-prime factors, derives the private exponent modulo `(p - 1) * (q - 1)`, and writes decimal `p`, `q`, `e`, `d`, and `n` fields.

## Important APIs and Data Structures
The local `rsa_key` structure contains five `mpz_t` values: `p`, `q`, `n`, `e`, and `d`. Helper APIs include `rsa_key_init`, `rsa_key_clear`, `rsa_key_write`, `mp_int_randomize`, `find_prime`, and `randomize`. The implementation relies on `mp_int_read_string`, `mp_int_mul`, `mp_int_sub`, `mp_int_add_value`, `mp_int_invmod`, `mp_int_to_string`, and `mp_int_is_prime`.

## Control Flow
`main` parses `-e <expt>`, validates and even-rounds the modulus bit count, opens an optional output file, initializes the key, optionally reads `e`, randomizes candidate `p` and `q`, and advances each candidate with `find_prime`. It computes Euler's totient in the temporary `n` field as `pq - p - q + 1`, then either reuses the supplied exponent or repeatedly randomizes `e` until `mp_int_invmod(e, phi, d)` succeeds. Finally it recomputes `n = p * q`, writes all fields, closes the stream, and clears the key.

## Dependencies
This file depends on C library I/O, allocation, string, getopt, and `/dev/random`, plus `imath.h` and `iprime.h`. It is an example client rather than part of the core arithmetic layer.

## Integration Points
It exercises prime search (`iprime.c`), modular inverse and multiplication (`imath.c`), and decimal conversion. The output is a simple text format that other examples or scripts could consume, but no parser is defined in this file.

## Risks
The generator reads from `/dev/random`, which can block and is platform-specific. The primality test is pseudoprime/Fermat based, not a modern RSA prime generation procedure. The public exponent can be random unless provided, which is unusual for production RSA. Error handling after `find_prime` calls ignores the returned result in `main`, and key generation does not enforce `p != q`. The example does not use secure memory clearing beyond zeroing the random byte buffer.

## Test and Build Signals
No in-file unit test exists. Build requires the imath and iprime objects plus POSIX getopt/unistd support. Runtime progress is printed to stderr with dots every 50 candidates and `+` on a probable prime. Successful behavior is observable through a valid decimal key dump.
