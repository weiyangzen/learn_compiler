# Research: sources/valgrind/none/tests/threadederrno.c

## Purpose
Checks thread-local `errno` behavior and POSIX `strerror_r` selection across multiple threads.

## Important APIs/Data Structures
`_XOPEN_SOURCE 600`, `pthread_create`, `pthread_join`, `fopen`, `errno`, and POSIX `strerror_r` are important.

## Control Flow
Two worker threads and main each try to open a different bogus file, format the resulting errno string into a local buffer, print the file pointer and errno, then join.

## Dependencies
Depends on pthreads, libc thread-local errno, and POSIX `strerror_r` semantics.

## Integration Points
Targets Valgrind handling of TLS-backed errno and libc interception in threaded programs.

## Risks
Output order is nondeterministic due to concurrent threads. Expected filters must account for scheduling while preserving each line content.

## Test/Build Signals
Success is three lines showing null file pointers and `ENOENT`-style error text.
