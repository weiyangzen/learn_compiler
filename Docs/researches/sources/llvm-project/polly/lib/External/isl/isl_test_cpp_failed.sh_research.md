# Research: sources/llvm-project/polly/lib/External/isl/isl_test_cpp_failed.sh

## Purpose
This shell script is a negative build test. It verifies that the target `isl_test_cpp_failed` cannot be built, which is used to catch cases where an intentionally invalid C++ binding use accidentally becomes accepted.

## Important APIs/Data Structures
There are no isl APIs directly used in this script. The relevant interface is the build-system target `isl_test_cpp_failed` and the shell variable `ret`, which stores the `make` exit code.

## Control Flow
The script runs `make isl_test_cpp_failed`, records the exit status, removes `.deps/isl_test_cpp_failed-isl_test_cpp.Tpo`, and exits according to `test $ret -ne 0`. Therefore the script succeeds only when the build fails.

## Dependencies
It depends on a POSIX-like shell, `make`, and the local build tree defining the negative-test target. It also assumes automake-style dependency tracking may create the `.Tpo` file named in the cleanup step.

## Integration Points
This script integrates with the test harness as a build-failure assertion, likely paired with compile-time type-safety checks in the C++ binding tests.

## Risks
The first line is `#/bin/sh` rather than a conventional shebang, so execution mode may depend on the harness invoking it with a shell. The cleanup path is specific to one dependency file name and may miss other generated artifacts if build rules change.

## Test/Build Signals
The script returns success when `make isl_test_cpp_failed` exits nonzero. A zero exit from `make` means the negative compile test failed and the script exits with failure.
