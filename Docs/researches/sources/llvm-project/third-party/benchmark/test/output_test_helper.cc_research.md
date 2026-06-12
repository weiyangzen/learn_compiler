# Research: sources/llvm-project/third-party/benchmark/test/output_test_helper.cc

## Purpose
This source implements the output-test framework declared in `output_test.h`, including regex substitution, stream matching, CSV result parsing, reporter multiplexing, and file reporter capture.

## Important APIs/Data Structures
Key internals include `GetTestCaseList`, `GetSubstitutions`, `PerformSubstitutions`, `CheckCase`, `CheckCases`, `TestReporter`, and `ResultsChecker`. Public functions implement `TestCase`, `AddCases`, `SetSubstitutions`, `RunOutputTests`, `SubstrCnt`, `AddChecker`, and `GetFileReporterOutput`.

## Control Flow
Output cases are collected in function-local statics. `RunOutputTests()` initializes benchmark flags, creates console/JSON/CSV reporters with string streams, runs benchmarks through a fan-out reporter, prints captured streams, checks error/output cases, and finally dispatches CSV-based result checks.

## Dependencies
It depends on internal benchmark API headers, `check.h`, `log.h`, `re.h`, `output_test.h`, file I/O, streams, random filename generation, and reporter classes.

## Integration Points
All output-based tests link this helper through the `output_test_helper` static library in CMake. It also provides file reporter capture used by aggregate-only tests.

## Risks
CSV splitting is intentionally simple and assumes reporter output shape. Temporary-file generation avoids common collisions but still has a race-like design. Substitution order matters and is preserved with a vector.

## Test/Build Signals
Failures from this helper usually appear as `BM_CHECK` diagnostics showing the expected regex, substituted regex, and nearby output line.
