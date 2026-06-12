# Research: sources/valgrind/memcheck/tests/arm64-freebsd/filter_stderr

## Purpose
This arm64 FreeBSD stderr filter delegates to the parent Memcheck stderr filter.

## Important APIs/Data Structures
Its only command is `../filter_stderr "$@"`.

## Control Flow
The script forwards stdin and all arguments to the shared filter.

## Dependencies
It depends on `/bin/sh` and `../filter_stderr`.

## Integration Points
Directory-local `.vgtest` files use this wrapper for standard normalization.

## Risks
Relative path assumptions must match the harness working directory.

## Test/Build Signals
Passing stderr comparisons indicate the wrapper remains valid.
