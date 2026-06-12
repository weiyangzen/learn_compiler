# Research: sources/valgrind/exp-bbv/tests/ppc32-linux/filter_stderr

## Purpose
PPC32 Linux exp-bbv stderr filter wrapper.

## Important APIs/Data Structures
The file is a two-line POSIX shell script that delegates to `../filter_stderr`.

## Control Flow
All stdin is passed to the parent directory's exp-bbv stderr filter and stdout is whatever the delegated filter emits.

## Dependencies
Depends on POSIX shell and the sibling parent `filter_stderr` script.

## Integration Points
Provides the architecture-local script name expected by PPC32 `.vgtest` files while centralizing the actual filtering logic.

## Risks
Relative path assumptions are strict. Moving the script or changing test working directories can break delegation.

## Test/Build Signals
Passing behavior is identical output to `sources/valgrind/exp-bbv/tests/filter_stderr`.
