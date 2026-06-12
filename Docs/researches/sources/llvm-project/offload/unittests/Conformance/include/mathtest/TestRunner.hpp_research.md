# Research: sources/llvm-project/offload/unittests/Conformance/include/mathtest/TestRunner.hpp

## Purpose
Top-level runner and reporting utilities for conformance tests.

## Important APIs/data structures
Defines `runTests`, `detail::runTest`, `printPreamble`, `printReport`, `printValue`, and worst-failing-case printers.

## Control flow
For each selected `TestConfig`, reset the generator, create a `DeviceContext`, construct a `GpuMathTest`, time execution, print a report, and merge pass/fail status. Unsupported configs are reported as warnings.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated into the `MathTest` support library and included by each conformance test executable.

## Risks
Unsupported platforms are non-fatal while actual result failures affect exit status. Report formatting is the main human debugging surface.

## Test/build signals
Every test main returns success based on `runTests`; stderr reports provider, platform, device, elapsed time, ULP tolerance, counts, and status.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/include/mathtest/TestRunner.hpp` (207 source lines) from work item `group_006395`.
