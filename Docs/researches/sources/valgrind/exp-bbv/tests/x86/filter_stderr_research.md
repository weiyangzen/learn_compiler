# Research: sources/valgrind/exp-bbv/tests/x86/filter_stderr

## Purpose
x86 exp-bbv stderr filter wrapper.

## Important APIs/Data Structures
The POSIX shell script delegates to `../filter_stderr`.

## Control Flow
Input streams through the shared parent stderr filter and normalized output is written to stdout.

## Dependencies
Depends on POSIX shell and the top-level exp-bbv `filter_stderr`.

## Integration Points
Used by x86 `.vgtest` files so they can refer to an architecture-local filter while sharing common behavior.

## Risks
Relative path breakage is the main risk. It deliberately performs no x86-specific normalization.

## Test/Build Signals
Passing output is identical to the parent `filter_stderr` result.
