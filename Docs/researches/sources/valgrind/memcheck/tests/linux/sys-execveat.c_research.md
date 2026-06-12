# Research: sources/valgrind/memcheck/tests/linux/sys-execveat.c

## Purpose
Tests Valgrind's validation for the Linux `execveat` syscall, including invalid directory descriptors, pathnames, flags, and argument vectors.

## Important APIs/data structures
Defines `sys_execveat` around `syscall(__NR_execveat)`, uses `DIR`, `opendir`, `dirfd`, `malloc`, `errno`, and `execveat` argument arrays.

## Control flow
The program opens `/bin`, obtains a directory fd, makes several failing `execveat` calls with deliberately invalid or undefined arguments, then attempts a valid `execveat(fd, "echo", ...)` that replaces the process on success.

## Dependencies
Requires Linux `execveat` syscall support; otherwise the wrapper returns `ENOSYS`. Uses `/bin/echo` and assumes `/bin` exists.

## Integration points
Connects to Memcheck syscall checking for exec-family path, argv/envp, and flag validation.

## Risks
The final successful call does not return, so cleanup after that point is unreachable. Undefined `flag` is read from allocated but uninitialized heap memory intentionally.

## Test/build signals
Expected Memcheck output includes warnings for malformed calls before the valid exec. If the syscall is unavailable, the final path reports `execveat` failure.
