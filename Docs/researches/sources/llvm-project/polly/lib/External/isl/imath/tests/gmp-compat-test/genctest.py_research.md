# Research: sources/llvm-project/polly/lib/External/isl/imath/tests/gmp-compat-test/genctest.py

## Purpose
`genctest.py` generates C test functions for each supported GMP API description. It can emit either real GMP calls or imath compatibility calls so both implementations can be driven through the same Python-level test harness.

## Important APIs and Data Structures
`APITest` contains generic code-generation methods for parameter naming, variable typing, initialization, API call emission, result extraction, and cleanup. `GMPTest` and `ImathTest` specialize type names and call prefixes. Top-level functions print GMP or imath headers and generated test functions.

## Control Flow
`main` reads `sys.argv[1]` as `gmp` or `imath`, prints the matching header, then iterates `gmpapi.apis`. APIs marked `custom_test` are skipped because their behavior is handled by custom C snippets. Generated functions initialize local variables from string/scalar parameters, call the target API, canonicalize selected rational outputs, serialize return and output values into a shared output buffer, and clear local GMP/imath values.

## Dependencies
The script imports `gmpapi` and its type descriptors. Generated GMP C includes `<gmp.h>` and `gmp_custom_test.c`; generated imath C includes `<gmp_compat.h>`, typedefs imath one-element array types, and includes `imath_custom_test.c`.

## Integration Points
The Makefile uses this script to produce `gmp_test.c` and `imath_test.c`. The generated symbols are consumed by the Python wrappers generated elsewhere in the same test directory.

## Risks
The generator assumes API descriptors accurately identify write-only and output parameters. It writes C into a flat output buffer with manual offsets and assumes enough space is provided by the harness. It normalizes comparison return values to `-1/0/1`, which is appropriate for comparison tests but would be wrong if descriptor names were misleading.

## Test and Build Signals
Running `./genctest.py gmp` or `./genctest.py imath` should emit compilable C. The Makefile's shared-object builds are the main validation signal.
