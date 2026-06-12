# Research: sources/valgrind/exp-bbv/tests/arm-linux/filter_stderr

## Purpose
This script provides the ARM Linux directory-local stderr filter entry point for exp-bbv tests. It reuses the shared parent stderr-normalization logic.

## Important APIs/data structures
The script is a POSIX shell wrapper containing a shebang and a single call to `../filter_stderr`.

## Control flow
When invoked, it runs the parent filter script relative to the ARM test directory. It does no local parsing or transformation.

## Dependencies
It depends on the parent `filter_stderr` script and the test harness invoking the wrapper from the expected directory. It also depends on `/bin/sh`.

## Integration points
ARM `.vgtest` descriptors can use this local filter path while sharing output normalization with other exp-bbv platform directories.

## Risks
Relative-path delegation is brittle if the working directory changes. Parent filter changes affect ARM tests immediately.

## Test/build signals
A pass signal is filtered stderr matching the ARM expected files. Failures can mean missing parent filter, permission problems, or changed exp-bbv summary output.
