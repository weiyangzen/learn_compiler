# Research: sources/llvm-project/offload/unittests/Conformance/include/mathtest/ErrorHandling.hpp

## Purpose
Fatal-error macros and declarations for conformance support code.

## Important APIs/data structures
Defines `FATAL_ERROR(Message)` and `OL_CHECK(ResultExpr)` macros, plus declarations for `reportFatalError` and `reportOffloadError`.

## Control flow
Support code wraps unrecoverable conditions and offload API results with file/line/function context before delegating to implementation functions.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated into the `MathTest` support library and included by each conformance test executable.

## Risks
Macros abort the process via LLVM fatal errors; they are appropriate for infrastructure failures but not for per-test unsupported cases that should return `Expected` errors.

## Test/build signals
Implemented in `ErrorHandling.cpp`; failure output should include expression, location, error code, and details.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/include/mathtest/ErrorHandling.hpp` (46 source lines) from work item `group_006395`.
