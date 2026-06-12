# Research: sources/valgrind/gdbserver_tests/filter_make_empty

## Purpose
Filter that intentionally emits nothing while preserving the discarded input in a diagnostic file.

## Important APIs/Data Structures
Uses `ps`, `date`, and `cat`, appending all information to `garbage.filtered.out`.

## Control Flow
The script writes parent process information, current date, and the complete stdin stream to `garbage.filtered.out`; it never writes the input to stdout.

## Dependencies
Depends on POSIX shell and common system tools `ps`, `date`, and `cat`.

## Integration Points
Used by tests where output should be ignored but debugging discarded content is still useful.

## Risks
The side-effect file can grow and can contain interleaved content if tests run concurrently. It intentionally hides output from expected comparisons.

## Test/Build Signals
Passing behavior is empty filtered stdout and appended diagnostic content in `garbage.filtered.out`.
