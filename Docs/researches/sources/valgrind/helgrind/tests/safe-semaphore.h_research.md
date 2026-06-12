# Research: sources/valgrind/helgrind/tests/safe-semaphore.h

## Purpose
This helper header wraps `sem_post` so tests can call it on deliberately bogus semaphores without aborting on newer glibc implementations.

## Important APIs/Data Structures
It defines static `sigjmp_buf env`, `abrt_handler`, `safe_sem_post()`, and a macro replacing `sem_post` with `safe_sem_post`.

## Control Flow
`safe_sem_post()` installs a SIGABRT handler, calls the real `sem_post` inside `sigsetjmp`, converts a caught abort into `-1` with `errno = EINVAL`, restores the original handler, and returns.

## Dependencies
It depends on POSIX semaphores, signals, setjmp, errno, and assertions.

## Integration Points
`tc18_semabuse.c` and `tc20_verifywrap.c` use this header to keep invalid semaphore tests alive long enough for Helgrind diagnostics.

## Risks
The global jump buffer and signal handler make the helper unsafe as a general concurrent abstraction. It intentionally masks aborts only for test scenarios.

## Test/Build Signals
Expected tests can provoke invalid `sem_post` behavior without process termination, enabling stable stderr comparison.
