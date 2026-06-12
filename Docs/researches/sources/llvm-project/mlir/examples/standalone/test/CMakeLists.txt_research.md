# Research: sources/llvm-project/mlir/examples/standalone/test/CMakeLists.txt

## Purpose
Configures the standalone lit test suite and its build dependencies.

## Important APIs/Data Structures
`configure_lit_site_cfg`, `STANDALONE_TEST_DEPENDS`, `add_lit_testsuite(check-standalone)`, `add_lit_testsuites`, and `add_subdirectory(CAPI)`.

## Control Flow
The file canonicalizes boolean settings, generates `lit.site.cfg.py`, lists tools/libraries needed by tests, conditionally adds plugin and Python module dependencies, creates the `check-standalone` target, and descends into C API tests.

## Dependencies
Depends on LLVM lit CMake helpers, standalone tool targets, FileCheck/count/not utilities, optional Python bindings, and optional plugin support.

## Integration Points
Integrated from standalone root CMake and provides the main regression-test target for the example project.

## Risks
Dependencies differ by platform and Python option; missing optional targets must stay synchronized with lit feature checks.

## Test/Build Signals
Signals are generated lit config and a working `check-standalone` target.
