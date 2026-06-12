# Research: sources/llvm-project/polly/lib/External/isl/imath/tests/gmp-compat-test/gendata.py

## Purpose
`gendata.py` generates randomized and boundary-heavy test vectors for the GMP compatibility harness. It emits lines that name an API and provide comma-separated arguments.

## Important APIs and Data Structures
The script defines integer boundary constants for signed/unsigned long, int, and short ranges. Generator functions create random `mpz`, signed integer, unsigned integer, and rational strings. `gen_args` builds Cartesian products by API parameter type. `blacklists`, `fixups`, and `custom` adjust generated data for division, exact division, powers, GCD/LCM, import/export, string conversion, and size-in-base coverage.

## Control Flow
At startup it iterates all `gmpapi.apis`, gets generated arguments, expands fixups for APIs requiring special relationships, filters blacklisted invalid cases, and prints `api|arg1,arg2,...` lines. Special fixups create divisible operands for exact division, avoid huge exponents, generate shared-factor GCD data, and produce extensive byte export/import combinations.

## Dependencies
The script imports Python `random` and local `gmpapi`. It uses Python integer arithmetic to shape expected-safe numeric strings but does not call GMP itself.

## Integration Points
The Makefile uses this script to create `random.tests`, which the compatibility `runtest` harness consumes. Its output must align with `genctest.py` and `gmpapi.py` descriptors.

## Risks
The data generator is random without an explicit seed in this file, so failures can be hard to reproduce unless the caller controls randomness externally. Cartesian products can be large, especially for import/export and size-in-base custom data. Blacklists prevent some invalid arguments but do not guarantee every generated case is cheap or semantically meaningful.

## Test and Build Signals
Successful execution prints test lines to stdout. The stronger signal is that `make runtest` can consume the generated `random.tests` without generation, compile, or runtime comparison failures.
