# Research: sources/valgrind/cachegrind/tests/filter_stderr

## Purpose
This is the generic Cachegrind stderr normalization script for tests. It removes nondeterministic counters and platform-specific cache warnings from tool output.

## Important APIs/Data Structures
The script uses `/bin/sh`, `dirname`, `../../tests/filter_stderr_basic`, `sed`, and `perl -p -e` substitutions.

## Control Flow
It first applies the basic Valgrind stderr filter, removes the Cachegrind banner/copyright lines, strips numeric values from refs/misses/miss-rate summaries, and deletes cache-configuration warning lines.

## Dependencies
It depends on the shared Valgrind `filter_stderr_basic`, POSIX shell utilities, and Perl.

## Integration Points
Most Cachegrind tests use this filter, directly or through wrapper filters, to compare stderr against stable `.exp` files.

## Risks
Overbroad regexes could hide meaningful output regressions; too-narrow regexes could make tests flaky across CPU cache configurations.

## Test/Build Signals
Stable passing Cachegrind stderr comparisons across architectures are the main validation signal.
