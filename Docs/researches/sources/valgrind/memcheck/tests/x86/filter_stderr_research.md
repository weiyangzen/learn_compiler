# Research: sources/valgrind/memcheck/tests/x86/filter_stderr

## Purpose
This local shell wrapper reuses the common Memcheck stderr filter for x86 tests.

## Important APIs and Data Structures
The script interface is a POSIX shell command that forwards all arguments to `../filter_stderr`.

## Control Flow
It starts `/bin/sh` and invokes the parent-directory filter with `"$@"`.

## Dependencies
It depends on the common filter existing one level up and on the test runner using the script from the expected directory context.

## Integration Points
Local `.vgtest` files can name `filter_stderr` while sharing common normalization behavior across Memcheck tests.

## Risks
Relative-path movement or direct invocation from a different directory can break the wrapper.

## Test/Build Signals
Successful use produces normalized stderr identical to the parent filter. It is distributed by `Makefile.am`.
