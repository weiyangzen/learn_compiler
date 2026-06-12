# Research: sources/valgrind/none/tests/threaded-fork.c

## Purpose
Checks that fork from a multithreaded process and thread creation in the child do not deadlock under Valgrind.

## Important APIs/Data Structures
`pthread_create`, `pthread_join`, `fork`, `waitpid`, `sleep`, and `exit` are central.

## Control Flow
The parent starts a sleeping thread, forks, the child creates and joins its own thread then exits, and the parent joins the original thread and waits up to ten seconds for the child before printing `PASS`.

## Dependencies
Depends on pthreads and fork/wait semantics in a multithreaded process.

## Integration Points
Integrates with Valgrind thread state cloning and post-fork child initialization.

## Risks
The timeout loop returns 0 even on timeout after printing failure, so harness output matters. Casting integers through `void *` is intentionally simple but nonportable in strict terms.

## Test/Build Signals
Expected stdout is `PASS`.
