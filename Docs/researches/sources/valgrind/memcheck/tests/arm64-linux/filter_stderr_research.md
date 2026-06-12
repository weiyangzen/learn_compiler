# Research: sources/valgrind/memcheck/tests/arm64-linux/filter_stderr

## Purpose
This local arm64 Linux stderr filter delegates to the parent Memcheck stderr normalization script.

## Important APIs/Data Structures
The script runs `../filter_stderr "$@"`.

## Control Flow
It forwards stdin and arguments to the shared filter.

## Dependencies
It depends on `/bin/sh` and `../filter_stderr`.

## Integration Points
Used by arm64 Linux `.vgtest` files for standard stderr normalization.

## Risks
The wrapper inherits all behavior and fragility of the parent filter.

## Test/Build Signals
Stable filtered stderr for the arm64 Linux scalar test indicates the wrapper is functioning.
