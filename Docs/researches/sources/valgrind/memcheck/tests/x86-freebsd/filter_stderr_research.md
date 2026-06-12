# Research: sources/valgrind/memcheck/tests/x86-freebsd/filter_stderr

## Purpose

`filter_stderr` delegates FreeBSD x86 stderr normalization to the parent Memcheck filter. It exists so local `.vgtest` files can reference an architecture-local filter path.

## Important APIs/Data Structures

The script contains a shell shebang and executes `../filter_stderr "$@"`. It has no data structures.

## Control Flow

All arguments are forwarded to the parent `filter_stderr` script. Stdin/stdout behavior is inherited from that script.

## Dependencies

It depends on `/bin/sh` and the parent `../filter_stderr` existing and being executable in the test tree.

## Integration Points

It integrates x86-FreeBSD-specific tests with the shared Memcheck stderr normalization pipeline.

## Risks

The relative path is fragile if the directory layout changes. Any behavior changes in the parent filter automatically affect this wrapper.

## Test/Build Signals

Success is transparent filtering equivalent to running `../filter_stderr` directly. Executable script mode is required for test harness use.
