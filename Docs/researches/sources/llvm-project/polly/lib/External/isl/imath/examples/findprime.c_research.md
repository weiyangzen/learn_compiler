# Research: sources/llvm-project/polly/lib/External/isl/imath/examples/findprime.c

## Purpose
`findprime.c` demonstrates imath primality support by finding the first probable prime at or above a supplied start value.

## Important APIs/data structures
It uses `mpz_t`, `mp_result`, `mp_int_init`, `mp_int_read_string`, `mp_int_compare_value`, `mp_int_find_prime`, `mp_int_to_string`, and `mp_int_clear` from `iprime.h`/imath.

## Control flow
The program requires one decimal start value, parses it into a multiprecision integer, rejects values `<= 131`, calls `mp_int_find_prime` in place, converts the result to a decimal string buffer, prints it, and clears the integer.

## Dependencies
It depends on standard I/O and imath's prime helper library.

## Integration points
Built by imath Makefile example targets and the MSVC makefile. It is an upstream demonstration program inside Polly's bundled external source.

## Risks
The fixed 4096-byte output buffer may be too small for extremely large inputs. Error messages print numeric imath result codes rather than strings. It performs probable-prime search, not a cryptographic key-generation workflow.

## Test/build signals
Tests should include a known start value with expected next prime, invalid input, too-small input, and a large enough value to exercise buffer sizing concerns. Build links `iprime` and imath.
