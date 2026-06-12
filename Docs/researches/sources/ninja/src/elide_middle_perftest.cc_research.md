# Research: sources/ninja/src/elide_middle_perftest.cc

## Purpose

Provides a standalone microbenchmark for `ElideMiddleInPlace` over plain and ANSI-colored sample strings.

## Important APIs/Data Structures

Uses `kTestInputs`, `GetTimeMillis`, nested repetition loops, `std::vector<int>` timings, and prints min/max/average milliseconds.

## Control Flow

The benchmark repeats up to 100 runs or five seconds, eliding each sample at every width from full length down to one, then summarizes timing distribution.

## Dependencies

Depends on `elide_middle.h`, `metrics.h`, C runtime headers, and STL vector.

## Integration Points

Gives maintainers a quick signal when modifying the elision algorithm used by terminal display code.

## Risks

It is not a correctness test and has host-dependent timing. It assumes at least one run completes before reading `times[0]`.

## Test/Build Signals

Build as a performance test target; signal is printed `min`, `max`, and `avg` runtime.
