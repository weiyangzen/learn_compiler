# Research: sources/valgrind/cachegrind/tests/filter_clreq3

## Purpose
This shell filter normalizes stderr for the `clreq3` Cachegrind client request test by removing the Cachegrind banner.

## Important APIs/Data Structures
It uses `/bin/sh`, `dirname`, the top-level `tests/filter_stderr_basic`, and `sed`.

## Control Flow
The script runs the basic stderr filter, then deletes the banner line beginning with `Cachegrind, a high-precision tracing profiler` and the following copyright line.

## Dependencies
It depends on `../../tests/filter_stderr_basic` relative to the Cachegrind tests directory.

## Integration Points
`clreq3.vgtest` can use this filter so expected stderr focuses on client-request behavior rather than standard tool banner text.

## Risks
If the banner text changes, the sed range may fail to remove it. The filter intentionally strips only this narrow region.

## Test/Build Signals
Passing `clreq3` stderr comparison is the relevant signal.
