# Research: sources/valgrind/none/tests/x86-freebsd/filter_stderr

## Purpose
Delegates x86-FreeBSD stderr filtering to the parent filter.

## Important APIs/Data Structures
The only API is shell execution of `../filter_stderr "$@"`.

## Control Flow
All arguments and input are passed to the parent filter unchanged.

## Dependencies
Depends on the parent filter script and POSIX shell.

## Integration Points
This connects the FreeBSD subdirectory to shared stderr normalization.

## Risks
Relative path assumptions are the main risk.

## Test/Build Signals
Success is transparent filter execution.
