# Research: sources/llvm-project/polly/lib/External/isl/imath/tests/gmp-compat-test/genpytest.py

## Purpose
`genpytest.py` is a Python generator for the GMP compatibility test harness. It emits a `wrappers.py`-style module that compares GMP-backed and imath-backed shared-library functions through `ctypes`, using the API metadata from `gmpapi.py`.

## Important APIs/Data Structures
The script imports `gmpapi.apis`, then emits helper functions for pass/fail reporting, C string comparison, raw byte comparison, and per-API wrapper dispatch. `print_api()` generates standard `test_<api>` functions with fixed output buffers. `test_mpz_export` and `test_mpz_import` are emitted as custom tests because pointer ownership, buffers, and byte counts need special handling.

## Control Flow
At startup, the main block writes the generated module to stdout. It prints a header, shared comparison helpers, generated wrapper functions for all non-custom APIs, and a name-to-wrapper map. Generated `run_test()` optionally forks before calling a wrapper, allowing crashes or aborts in a single operation to be isolated.

## Dependencies
The generator depends on `gmpapi.py` for the API list and custom-test flag. The generated code depends on Python `ctypes`, `os`, `sys`, and `binascii`, plus loaded `gmp_test.so` and `imath_test.so` objects supplied by `runtest.py`.

## Integration Points
This file sits between the declarative API inventory in `gmpapi.py` and the runtime comparator in `runtest.py`. Build or test rules can regenerate wrappers whenever the compatibility API list changes.

## Risks
Generated wrappers use fixed 4096-byte string buffers for most APIs, so unexpectedly long textual outputs may truncate. The custom export test allocates large but finite sentinel buffers. Fork mode depends on Unix `os.fork`, limiting portability.

## Test/Build Signals
The main signal is successful generation of importable wrapper code and successful execution by `runtest.py`. Failures surface as Python syntax/import errors, missing wrapper names, or mismatched GMP/imath output lines.
