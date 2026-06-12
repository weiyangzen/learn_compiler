# Research: sources/llvm-project/offload/unittests/Conformance/lib/ErrorHandling.cpp

## Purpose
Implementation of fatal error reporting helpers used by conformance support macros.

## Important APIs/data structures
Defines `reportFatalError` and `reportOffloadError` using `llvm::report_fatal_error` and liboffload result details.

## Control flow
Macros pass message/expression and source location here; functions format detailed diagnostics and terminate without generating crash diagnostics.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated into the `MathTest` support library and included by each conformance test executable.

## Risks
All `OL_CHECK` failures are fatal, so recoverable unsupported cases should avoid this path and use `llvm::Expected` instead.

## Test/build signals
Failure output includes location, function, expression, error code, and details.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/lib/ErrorHandling.cpp` (51 source lines) from work item `group_006395`.
