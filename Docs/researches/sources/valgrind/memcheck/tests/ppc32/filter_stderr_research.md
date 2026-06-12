# Research: sources/valgrind/memcheck/tests/ppc32/filter_stderr

## Purpose

`ppc32/filter_stderr` is a small wrapper that reuses the parent Memcheck stderr filter for ppc32-specific tests.

## Important APIs and Data Structures

The script has no internal data structures. Its only command is `../filter_stderr "$@"`, preserving all caller-supplied arguments.

## Control Flow

The shell runs with `/bin/sh`, invokes the parent directory's `filter_stderr`, passes through arguments, and exits with that command's status.

## Dependencies

It depends on a POSIX shell and the existence/executability of `sources/valgrind/memcheck/tests/filter_stderr` relative to this subdirectory.

## Integration Points

The wrapper integrates ppc32 `.vgtest` files with the shared stderr normalization logic while allowing tests to refer to a local `filter_stderr` script.

## Risks

The relative path is the main risk; moving the script or running it from an unexpected working directory can break filtering. Any behavior change in the parent filter automatically affects ppc32 expected stderr matching.

## Test and Build Signals

Useful signals are executable script permissions, successful invocation from the test harness, and normalized stderr matching the ppc32 `.stderr.exp` files.
