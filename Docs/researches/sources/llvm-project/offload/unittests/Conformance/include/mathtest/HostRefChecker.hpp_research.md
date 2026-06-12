# Research: sources/llvm-project/offload/unittests/Conformance/include/mathtest/HostRefChecker.hpp

## Purpose
Host-side result checker that compares GPU outputs against a reference host function using ULP distance.

## Important APIs/data structures
Defines `HostRefChecker<Func>` with `check`, `ResultType`, and tuple-based input extraction over LLVM array refs.

## Control flow
For each output index, constructs input tuple, computes expected value by calling `Func`, computes ULP distance, marks failure against `FunctionConfig<Func>::UlpTolerance`, and reduces in parallel.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated into the `MathTest` support library and included by each conformance test executable.

## Risks
Host library behavior is the oracle; differences in errno/fenv or NaN payload policy are normalized only through `computeUlpDistance` rules.

## Test/build signals
Conformance report max ULP and failure details are produced from this checker unless a test supplies a custom checker.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/include/mathtest/HostRefChecker.hpp` (100 source lines) from work item `group_006395`.
