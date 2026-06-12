# Research: sources/llvm-project/openmp/tools/archer/tests/CMakeLists.txt

## Purpose

configure the libarcher lit test suite.

## Important APIs and Data Structures

atomic capability checks, `LIBARCHER_TEST_FLAGS`, `pythonize_bool()`, `add_openmp_testsuite(check-libarcher, ...)`, and `configure_file(lit.site.cfg.in, ...)`.

## Control Flow

The file detects whether `libatomic` is needed, converts booleans for lit config, adds a `tsan` dependency if present, registers `check-libarcher`, and writes the site config.

## Dependencies

CMake commands/functions: `include`, `include`, `check_function_exists`, `if`, `check_library_exists`, `else`, `set`, `endif`, `set`, `set`, `macro`, `if`.

## Integration Points

This integrates with the OpenMP/LLVM CMake build graph and lit test registration.

## Risks

CMake variable scope and optional target existence are the main risks; this file must remain compatible with both in-tree LLVM project builds and runtimes builds where some dependencies are absent.

## Test and Build Signals

Build signal is successful compilation of this source in its parent test/build context. The surrounding Archer suite generally depends on TSan-capable builds.
