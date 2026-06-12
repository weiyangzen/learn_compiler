# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/mmaptest03.c

## Purpose
Checks that file-backed mappings survive close and fork, and that parent/child unmaps fault only the unmapped view.
Source comments identify this as: - Checks if mapping of already closed file survives fork() / - Checks if mapping the same region of the same file twice.

## Important APIs/Data Structures
Important API calls and families: `sigprocmask`, `sigemptyset`, `sigaddset`, `waitpid`, `fork`, `unlink`, `write`, `open`, `close`, `fstat`, `mmap`, `munmap`, `signal`, `exit`.
Key functions in this file: `perror_exit`, `sigsegv`, `main`.
Data structures: `struct stat`.
Notable file-scope state: `sigset_t unblock_sigsegv`, `static const char *msg`, `static const char *what`, `char const line[] = "y1 y1 y1 y1 y1 y1 y1 y1 y1 y1 y1 y1 y1 y1 y1 y1 y1"`.

## Control Flow
`main` drives the scenario: it prepares local state, invokes the target API sequence, checks return values, and exits nonzero on failure.
Where process control is used, the parent starts a child, the child performs a narrow action or exits with a code, and the parent reaps it to determine pass/fail.
The mapping path creates or opens backing storage when needed, maps regions, probes accessibility/content, then unmaps or syncs to test lifetime and sharing semantics.
Signal handling participates in validation, either to observe child termination, recover from deliberate faults, or inspect inherited dispositions.
Filesystem state is deliberately created and mutated; expected errno values and cleanup order are part of the behavior under test.

## Dependencies
System includes: `<stdio.h>`, `<stdlib.h>`, `<signal.h>`, `<setjmp.h>`, `<unistd.h>`, `<fcntl.h>`, `<sys/stat.h>`, `<sys/mman.h>`, `<sys/wait.h>`, `<errno.h>`, `<string.h>`.

## Integration Points
Exercises Cygwin virtual-memory and file-handle lifetime behavior through POSIX `mmap` APIs.

## Risks
Process tests must reap every child and avoid leaking child processes when an assertion or early failure path fires.
Deliberate fault probing depends on signal recovery and page-size behavior; failed cleanup can leave temporary files or mapped views.

## Test/Build Signals
Child status is part of the signal: the parent expects normal exit and specific status or pid values.
Mapping tests also use printed errno diagnostics and nonzero exits after failed content or fault checks.
