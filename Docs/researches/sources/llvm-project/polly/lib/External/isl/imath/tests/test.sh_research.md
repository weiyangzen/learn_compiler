# Research: sources/llvm-project/polly/lib/External/isl/imath/tests/test.sh

## Purpose
`test.sh` is the imath test-suite driver. It runs unit test cases through `../imtest`, verifies several pi-computation outputs against fixtures, and then runs named regression binaries.

## Important APIs/Data Structures
The script is procedural shell code. Key commands are `../imtest *.tc`, `grep -v 'OK'`, `../pi`, `tr -d '\r\n'`, `cmp -s`, and execution of regression programs listed in the `for bug in bug-swap` loop. Temporary files are named under `/tmp` using the shell PID.

## Control Flow
The script enables `pipefail`, checks for `../imtest`, runs all `.tc` cases, checks for `../pi`, runs three pi comparisons, removes each temporary file, then runs regression tests. Missing `imtest` exits 2; missing `pi` exits 1; failed unit-test filtering exits 1.

## Dependencies
It depends on Bash, the `imtest` and `pi` binaries one directory above the tests directory, `.tc` unit case files, the three `pi*.txt` fixtures, standard Unix text utilities, and a `bug-swap` executable.

## Integration Points
This script is a top-level integration point for imath validation. It combines unit cases, numeric-output fixture checks, and explicit regression executables.

## Risks
The pi comparison branches print `FAILED` but do not exit nonzero immediately, so pi fixture failures may not fail the whole script. The listed pi fixtures are empty in this checkout, which likely causes false failures. Temporary-file names are predictable.

## Test/Build Signals
Healthy execution prints `ALL PASSED`, each pi `PASSED ... digits` message, runs `bug-swap`, and exits zero.
