# Research: sources/valgrind/none/tests/x86-solaris/filter_stderr

## Purpose
Delegates x86-Solaris stderr normalization to the parent filter.

## Important APIs/Data Structures
The only API is shell execution of `../filter_stderr`.

## Control Flow
The script runs the parent filter directly.

## Dependencies
Depends on the parent script and POSIX shell.

## Integration Points
Used by x86-Solaris `.vgtest` files for common stderr cleanup.

## Risks
Relative path assumptions are the only meaningful risk.

## Test/Build Signals
Success is filtered stderr identical to the parent behavior.
