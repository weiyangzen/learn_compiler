# Research: sources/llvm-project/polly/lib/External/isl/imath/tests/gmp-compat-test/runtest.py

## Purpose
`runtest.py` is the runtime driver for GMP compatibility tests. It reads text test cases, converts arguments using `gmpapi.py` metadata, invokes generated wrappers, and compares `gmp_test.so` against `imath_test.so`.

## Important APIs/Data Structures
`run_tests(test_file, options)` is the main executor. It tracks pass/failure counts and failing lines. `parse_args()` defines `--fork`, `--verbose`, `--progress`, and `--skip`. Type constants imported from `gmpapi.py` drive conversions into `ctypes.c_ulong`, `ctypes.c_long`, `ctypes.c_void_p`, `ctypes.c_size_t`, `ctypes.c_int`, byte strings, or null pointers.

## Control Flow
The main block parses options, loads `gmp_test.so` and `imath_test.so`, sets flags in generated `wrappers`, then runs each requested test file. Each non-comment line is split into `name|args`, resolved to API metadata and a generated wrapper, converted to call arguments, and executed. Results are accumulated and summarized at the end.

## Dependencies
The script depends on Python `ctypes`, `optparse`, `gmpapi`, and a generated `wrappers` module. It also depends on shared libraries named exactly `gmp_test.so` and `imath_test.so` in the runtime loader path.

## Integration Points
It consumes wrappers emitted by `genpytest.py` and API metadata from `gmpapi.py`. It is the final comparator for both generated API tests and the custom import/export probes.

## Risks
The expression `bytes(input_args[i]).encode("utf-8")` is Python-version sensitive. On modern Python 3, `bytes(str)` without an encoding is invalid. Loading shared objects by bare filename also depends on the current working directory and dynamic loader behavior.

## Test/Build Signals
A healthy run prints per-file and total pass/failure counts. Failures include the original failing test lines, which are suitable for reproduction with `--skip` or verbose/progress options.
