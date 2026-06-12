# Research: sources/llvm-project/openmp/libompd/test/CMakeLists.txt

## Purpose
This CMake file wires the libompd test directory into LLVM's lit infrastructure. It configures generated lit site files and registers the OMPD test suite when libompd testing is enabled.

## Important APIs/Data Structures
- `configure_lit_site_cfg` creates a build-tree lit configuration from the source template.
- `add_lit_testsuite` registers `check-libompd`-style execution for the configured OMPD tests.
- Variables such as `OPENMP_BINARY_DIR`, `OPENMP_LLVM_TOOLS_DIR`, `LIBOMPD_TEST_COMPILER`, and libomp/libompd library paths feed `lit.cfg` substitutions.

## Control Flow
During CMake configuration, this file prepares the lit configuration and defines the test target. Actual test execution is deferred to LLVM lit, which discovers `.c` files and applies `lit.cfg` substitutions.

## Dependencies
It depends on LLVM's lit CMake helpers, built libomp/libompd artifacts, the GDB plugin path, FileCheck, and an OpenMP-capable test compiler.

## Integration Points
The file connects `libompd/test/lit.cfg` and the source tests under `api_tests` and `openmp_examples` to the broader OpenMP/LLVM test targets.

## Risks
Incorrect path variables produce tests that configure but cannot find compilers, libraries, GDB scripts, or FileCheck at runtime. Because tests are debugger-driven, build-tree relative paths are especially fragile.

## Test/Build Signals
CMake configuration should generate the lit site config and expose the libompd test suite. Lit execution then compiles individual tests and validates GDB/FileCheck output.
