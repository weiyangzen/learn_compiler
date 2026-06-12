# Research: sources/llvm-project/polly/lib/External/isl/imath/iprime.h

## Purpose
`iprime.h` declares imath's pseudoprimality and prime-search API.

## Important APIs and Data Structures
It exposes `mp_int_is_prime(mp_int z)` and `mp_int_find_prime(mp_int z)`. Both operate directly on `mp_int`; `mp_int_find_prime` mutates its input to the first apparent prime at or above the starting value.

## Control Flow
The header has no runtime logic. Comments define the expected return shape: `MP_TRUE` for probable prime, `MP_FALSE` for definitely composite, or an error code.

## Dependencies
It includes `imath.h` for `mp_int` and `mp_result`, and uses `extern "C"` guards for C++.

## Integration Points
Included by `iprime.c`, `examples/rsakey.c`, and `imdrover.c`. It bridges core integer arithmetic with prime-oriented examples and tests.

## Risks
The word "prime" in the API names can overstate the implementation, which is pseudoprimality based. Callers needing cryptographic-grade prime validation need additional checks.

## Test and Build Signals
Build correctness is checked by compiling `iprime.c` and any clients. Runtime tests flow through the `isprime` test handler.
