# Research: sources/llvm-project/polly/lib/External/isl/isl_test_cpp-checked.cc

## Purpose
This executable tests the checked isl C++ interface, where errors are represented by explicit wrapper values such as `isl::boolean`, `isl::stat`, null objects, and `isl::size` instead of exceptions.

## Important APIs/Data Structures
The file includes `isl/cpp-checked.h`, aliases `namespace isl { using namespace checked; }`, and then imports shared tests from `isl_test_cpp-generic.cc` with macros mapping boolean and size behavior. It adds checked-specific tests for `isl::boolean`, `isl::stat`, `foreach_basic_set`, `every_set`, schedule node traversal, and `ast_build` callbacks.

## Control Flow
`main` creates an isl context and runs common C++ binding tests for pointers, constructors, parameters, returns, spaces, schedule trees, AST generation, and AST expressions. Checked-only callback failures return `isl::stat::error`, `isl::boolean::error`, or null objects, and the test asserts those results directly.

## Dependencies
It depends on the generic C++ test include, standard vectors/strings/limits, and isl options. It assumes checked bindings expose parallel APIs with explicit `is_true`, `is_false`, `is_error`, `is_ok`, and `is_null` predicates.

## Integration Points
This file verifies that generated checked bindings remain compatible with the shared generic test suite while preserving checked-mode error propagation. It complements the unchecked C++ tests that expect exceptions.

## Risks
The generic include is compiled under macro overrides, so a macro mismatch can silently change the meaning of common assertions. Callback failure coverage is focused on representative traversal APIs, not every checked callback in isl.

## Test/Build Signals
Successful execution exits with `EXIT_SUCCESS`. Assertion failures print file, line, and expression before exiting with `EXIT_FAILURE`.
