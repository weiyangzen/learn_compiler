# Research: sources/llvm-project/openmp/runtime/test/CMakeLists.txt

## Purpose
This CMake file configures the libomp runtime test suite. It detects support libraries, normalizes feature booleans for lit configuration, declares test dependencies, and registers the `check-libomp` and `check-ompt` test targets.

## Important APIs/data structures
Important CMake operations include `check_library_exists`, `check_function_exists`, `pythonize_bool`, `update_test_compiler_features`, `add_library(ompt-print-callback INTERFACE)`, `add_custom_target(libomp-test-depends)`, `add_openmp_testsuite`, and `configure_file`. Key variables include `LIBOMP_HAVE_LIBM`, `LIBOMP_HAVE_BUILTIN_ATOMIC`, `LIBOMP_HAVE_LIBATOMIC`, `LIBOMP_USE_HWLOC`, `LIBOMP_OMPT_SUPPORT`, `LIBOMP_TASKGRAPH_EXPERIMENTAL`, and `OPENMP_TEST_COMPILER_FEATURE_LIST`.

## Control flow
CMake first probes for `libm` and builtin or library atomics. It converts several CMake booleans to Python booleans for lit substitution, appends the architecture to the compiler feature list, creates an interface target for OMPT callback headers, sets dependencies on `omp` and optionally `flang-rt`, registers the normal and OMPT test suites, then configures `lit.site.cfg` from `lit.site.cfg.in`.

## Dependencies
The file depends on OpenMP runtime CMake helper macros defined elsewhere, CMake's check modules, the `omp` target, optional `flang-rt`, and the lit configuration template in the same test tree.

## Integration points
It bridges the runtime build to LLVM's lit testing infrastructure. The affinity tests in this work item are discovered through the configured libomp test suite and inherit substitutions and feature flags generated here.

## Risks
Incorrect boolean conversion can generate invalid Python configuration. Missing `libatomic` detection can break targets where atomics are not compiler builtins. Test target dependency changes can cause tests to run before runtime artifacts exist.

## Test/build signals
Successful CMake configuration should produce `lit.site.cfg`, `check-libomp`, and `check-ompt`. Running `ninja check-libomp` or the equivalent build target is the broad validation signal.
