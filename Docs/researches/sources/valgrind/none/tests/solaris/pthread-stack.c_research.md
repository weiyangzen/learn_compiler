# Research: sources/valgrind/none/tests/solaris/pthread-stack.c

## Purpose
Regresses Solaris thread stack recognition for file-backed pthread stacks during signal delivery and guard-page discovery.

## Important APIs/Data Structures
`pthread_attr_setstack`, `mmap`, `open`, `write`, `calloc`, `sigaction`, `setjmp`/`longjmp`, `SIGSEGV`, and file-backed mappings are the important APIs.

## Control Flow
`main` installs a SIGSEGV handler, creates a backing file, maps a private stack region, assigns it to a child thread, and joins the child. The child walks downward through stack memory until a guard-page SIGSEGV longjmps back and prints a marker.

## Dependencies
Depends on pthreads, mmap, signal handling, and file-backed stack support on Solaris.

## Integration Points
Integrates with Valgrind stack-growth and stack-segment classification logic. It verifies that non-anonymous stack mappings are still recognized during signal delivery.

## Risks
The handler uses `longjmp` from a signal context, and the test intentionally faults, so behavior is tightly tied to platform signal semantics. It also creates and unlinks a file named `FILE` in the working directory.

## Test/Build Signals
Successful output includes the guard-page walk message and `plugh`, with no Valgrind fatal stack-extension error.
