# Research: sources/valgrind/tests/filter_numbers

## Purpose
This regression-test filter normalizes decimal numbers and comma-grouped numbers so expected output comparisons are stable across runs and machines.

## Important APIs/Data Structures
The script exposes a stdin-to-stdout filter interface. It has no internal data structures beyond the invoked shell/perl command.

## Control Flow
The shell runs a single command: a Perl substitution for normalization filters, or `cat > /dev/null` for the sink filter.

## Dependencies
Depends on `/bin/sh`; the substitution filters also depend on Perl being available in the test environment.

## Integration Points
Used in Valgrind `.vgtest` pipelines to post-process tool output before comparison with `.exp` files.

## Risks
Over-broad normalization can hide meaningful numeric differences. Under-broad patterns can leave nondeterministic output in regression logs.

## Test/Build Signals
The test signal is stable diff output after filtering; direct execution should preserve exit status 0 for normal input processing.
