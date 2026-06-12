# Research: sources/valgrind/none/tests/filter_stderr

## Purpose
Primary none-test stderr filter that removes tool headers and anonymizes addresses.

## Important APIs/Data Structures
The script interface is its shebang and pipeline behavior. It uses `sed`, `dirname`, `sh` and passes stdin/stdout through normalization commands. First tokens: `#! /bin/sh dir=`dirname $0` $dir/../../tests/filter_stderr_basic | # Remove "Nulgrind, ..." line and the following copyright line. sed "/^Nulgrind, the minimal Valgrind tool/ , /./`.

## Control Flow
Control flow is linear shell execution: set a helper path when needed, pipe incoming test output through one or more normalizers, and emit stable text for comparison. Interpreter test scripts simply print a fixed line through their declared shell.

## Dependencies
Dependencies are the declared interpreter, common Unix text tools, and any referenced sibling filters such as `../filter_stderr` or shared Valgrind test filters under `../../tests`.

## Integration Points
Integration is via `.vgtest` filter declarations or Automake `dist_noinst_SCRIPTS`; the regression harness uses the script to make nondeterministic output comparable across hosts.

## Risks
Risks include host-specific tool behavior, missing non-POSIX interpreters under `/usr/local/bin`, overly broad substitutions that hide real regressions, and path assumptions when invoked outside the test directory.

## Test/Build Signals
Test signals are deterministic filtered output, executable script permissions in the source distribution, and expected-output diffs that show only meaningful behavioral changes.
