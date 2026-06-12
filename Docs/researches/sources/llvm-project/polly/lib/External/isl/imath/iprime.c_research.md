# Research: sources/llvm-project/polly/lib/External/isl/imath/iprime.c

## Purpose
`iprime.c` provides pseudoprimality testing and simple next-prime search for imath integers. It is used by the RSA key-generation example and the test driver.

## Important APIs and Data Structures
The file exposes `mp_int_is_prime` and `mp_int_find_prime`. It contains a static table of small primes up to 997 used for trial division and Fermat witnesses.

## Control Flow
`mp_int_is_prime` rejects values less than two, checks exact equality and divisibility against each small prime, then performs Fermat tests for the first ten table primes by checking whether `witness^z mod z` equals the witness. `mp_int_find_prime` makes an even starting value odd, then increments by two until `mp_int_is_prime` returns `MP_TRUE` or an error.

## Dependencies
It includes `iprime.h` and stdlib. Arithmetic is delegated to `mp_int_compare_value`, `mp_int_div_value`, `mp_int_exptmod_bvalue`, `mp_int_add_value`, and parity helpers from `imath.h`.

## Integration Points
`examples/rsakey.c` uses this file to locate prime candidates. `imdrover.c` exposes `isprime` test cases through `test_is_prime`.

## Risks
This is a pseudoprime test, not a deterministic primality proof for arbitrary large inputs. Fermat pseudoprimes and Carmichael numbers can pass. The search increments linearly and can be expensive for large inputs.

## Test and Build Signals
The `isprime` handler in `imdrover.c` can validate expected `MP_TRUE` and `MP_FALSE` outcomes. Build requires linking with `imath.c`.
