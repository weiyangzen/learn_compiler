# Research: sources/valgrind/memcheck/tests/x86-freebsd/filter_arg_check

## Purpose

`filter_arg_check` normalizes verbose syscall-trace output for the x86 FreeBSD scalar argument check. It keeps only the `sendfile` syscall line and removes unstable process/thread identifiers.

## Important APIs/Data Structures

The script is a POSIX shell pipeline using `grep "SYSCALL.*sendfile"` and two `sed` transformations. It has no persistent data structures.

## Control Flow

Input is read from stdin. The script filters to sendfile syscall lines, strips Valgrind `==...` prefixes, and normalizes bracketed numeric IDs to `[xxxxx`.

## Dependencies

It depends on `/bin/sh`, `grep`, and `sed` with extended-regex support through `sed -E`.

## Integration Points

It supports the FreeBSD `scalar_arg_check` test, where `sendfile` is the x86 syscall with eight arguments and trace output would otherwise be too noisy for stable expected files.

## Risks

If Valgrind trace formatting changes, the grep or sed patterns may remove too much or too little. The filter is intentionally specialized to `sendfile` and would not be correct for other scalar tests.

## Test/Build Signals

Success is stable filtered output containing only the relevant sendfile syscall line with normalized IDs. Executable permissions on the script are part of the build/test signal.
