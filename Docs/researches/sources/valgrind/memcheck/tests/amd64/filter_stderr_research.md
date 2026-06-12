# Research: sources/valgrind/memcheck/tests/amd64/filter_stderr

## Purpose
This shared amd64 stderr filter delegates to the parent Memcheck stderr normalization script.

## Important APIs/Data Structures
The script is a thin wrapper around `../filter_stderr "$@"`.

## Control Flow
It forwards arguments and standard input to the parent filter.

## Dependencies
It depends on `/bin/sh` and `../filter_stderr`.

## Integration Points
amd64 `.vgtest` files use this local name for standard stderr normalization.

## Risks
The relative path must match harness working-directory assumptions.

## Test/Build Signals
Passing expected stderr comparisons for amd64 tests indicate the wrapper remains valid.
