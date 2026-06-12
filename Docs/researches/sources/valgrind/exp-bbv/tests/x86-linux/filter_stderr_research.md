# Research: sources/valgrind/exp-bbv/tests/x86-linux/filter_stderr

## Purpose
x86 Linux exp-bbv stderr filter wrapper.

## Important APIs/Data Structures
Simple POSIX shell wrapper that executes `../filter_stderr`.

## Control Flow
The script forwards stdin to the shared exp-bbv stderr filter and emits the normalized stream.

## Dependencies
Depends on POSIX shell and the parent directory's `filter_stderr`.

## Integration Points
Gives Linux x86 `.vgtest` files an architecture-local filter path while reusing central filtering behavior.

## Risks
Only the relative path is encoded here. Directory layout changes can break all tests that reference this wrapper.

## Test/Build Signals
Output should match the top-level exp-bbv stderr filter exactly.
