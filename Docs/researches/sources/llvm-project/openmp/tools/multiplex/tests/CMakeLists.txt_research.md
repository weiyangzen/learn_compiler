# Research: sources/llvm-project/openmp/tools/multiplex/tests/CMakeLists.txt

## Purpose
This CMake file configures the OMPT multiplex lit tests. It defines test compiler flag plumbing, locates include directories for the print-callback helper target, registers the test suite, and emits a configured lit site file.

## Important APIs/data structures
The file defines a `pythonize_bool` macro for boolean conversion, the cache variable `OMPT_LOAD_CLIENT_TEST_CFLAGS`, and the CMake variable `OMPT_PRINT_CALLBACKS_DIR` via `get_target_property`. It calls `add_openmp_testsuite(check-ompt-multiplex ...)` to attach the test tree to OpenMP testing.

## Control flow
CMake includes function/library check modules, defines helper state, reads the `ompt-print-callback` target's interface include directories, registers the multiplex test suite with dependency on `omp`, then configures `lit.site.cfg.in` into `lit.site.cfg` with the current CMake variables.

## Dependencies
It depends on OpenMP's CMake infrastructure providing `add_openmp_testsuite`, an `omp` target, and an `ompt-print-callback` target. It also depends on a `lit.site.cfg.in` template in the same test directory.

## Integration points
The produced `check-ompt-multiplex` target integrates these tests into the broader OpenMP test workflow. `OMPT_PRINT_CALLBACKS_DIR` feeds `lit.cfg` so test compilation can include callback printing headers.

## Risks
If `ompt-print-callback` is unavailable or does not expose `INTERFACE_INCLUDE_DIRECTORIES`, lit compilation substitutions will be incomplete. The `OMPT_LOAD_CLIENT_TEST_CFLAGS` cache variable name is specific to these tests and must remain aligned with any lit template usage.

## Test/build signals
Successful configuration creates `lit.site.cfg` and registers `check-ompt-multiplex`. A working build should allow lit to compile `.c` tests into OMPT tools and applications.
