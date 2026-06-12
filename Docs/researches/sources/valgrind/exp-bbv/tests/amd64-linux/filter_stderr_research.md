# Research: sources/valgrind/exp-bbv/tests/amd64-linux/filter_stderr

## Purpose
This script provides the amd64-linux directory-local stderr filter entry point for exp-bbv tests. It delegates filtering to the shared parent `../filter_stderr` script.

## Important APIs/data structures
The entire script is a POSIX shell wrapper with a `#! /bin/sh` shebang and one command: `../filter_stderr`.

## Control flow
When invoked by the test harness, the script executes the parent filter in the platform test hierarchy. It does not process arguments or alter the environment itself.

## Dependencies
It depends on the parent `filter_stderr` script being executable and located one directory up. It also depends on the current working directory convention used by Valgrind's test harness.

## Integration points
`.vgtest` descriptors in `amd64-linux` can reference this local script while sharing normalization logic with other exp-bbv test directories.

## Risks
Because the wrapper uses a relative path, it fails if invoked from an unexpected working directory. Any behavior change in the parent filter affects this platform directory.

## Test/build signals
A pass signal is normalized stderr matching the relevant `.stderr.exp` file. Failures generally indicate the parent filter was not found/executable or the underlying exp-bbv summary changed.
