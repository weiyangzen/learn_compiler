# Research: sources/llvm-project/offload/unittests/Conformance/include/mathtest/TestResult.hpp

## Purpose
Accumulating result type for math conformance checks.

## Important APIs/data structures
Defines `TestResult<OutType, InTypes...>` with nested `TestCase`, accumulation, pass/fail queries, failure counts, max ULP distance, and worst failing case storage.

## Control flow
Each checked element creates or contributes a result; reductions accumulate counts and preserve the worst failing example for reporting.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated into the `MathTest` support library and included by each conformance test executable.

## Risks
Worst-case tie-breaking and accumulation semantics affect diagnostics. Keeping full input tuples in worst cases can be costly but bounded to one case.

## Test/build signals
Printed by `TestRunner` reports; failure count and max ULP are key observable signals.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/include/mathtest/TestResult.hpp` (86 source lines) from work item `group_006395`.
