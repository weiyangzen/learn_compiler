# Research: sources/valgrind/gdbserver_tests/solaris/filter_stderr

## Purpose
Solaris gdbserver stderr filter wrapper.

## Important APIs/Data Structures
Simple POSIX shell wrapper that delegates to `../filter_stderr`.

## Control Flow
Stdin is passed through the parent gdbserver stderr filter and stdout is the normalized result.

## Dependencies
Depends on POSIX shell and parent directory `filter_stderr`.

## Integration Points
Used by Solaris-specific `.vgtest` expectations while sharing common gdbserver filtering logic.

## Risks
Relative path assumptions are strict. It performs no Solaris-specific filtering beyond whatever the parent filter does.

## Test/Build Signals
Passing output matches the parent gdbserver stderr filter.
