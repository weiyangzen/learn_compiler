# Research: sources/valgrind/memcheck/tests/arm64/filter_stderr

## Purpose
This arm64 architecture stderr filter delegates to the shared parent Memcheck stderr filter.

## Important APIs/Data Structures
The script contains a single `../filter_stderr "$@"` invocation.

## Control Flow
It forwards arguments and stdin to the parent filter.

## Dependencies
It depends on `/bin/sh` and `../filter_stderr`.

## Integration Points
Used by arm64 architecture `.vgtest` files for standard stderr normalization.

## Risks
The wrapper relies on the harness invoking it from the expected directory.

## Test/Build Signals
Stable filtered stderr for arm64 tests indicates this wrapper works.
