# Research: sources/valgrind/none/tests/x86-linux/filter_stderr

## Purpose
Delegates x86-Linux stderr normalization to the parent filter.

## Important APIs/Data Structures
The only API is shell execution of `../filter_stderr`.

## Control Flow
The script invokes the parent filter with inherited stdin/stdout.

## Dependencies
Depends on the parent script and POSIX shell.

## Integration Points
It is the local hook used by x86-Linux `.vgtest` files.

## Risks
Relative path or executable-bit problems would affect all tests in the directory.

## Test/Build Signals
Success is parent-filter output.
