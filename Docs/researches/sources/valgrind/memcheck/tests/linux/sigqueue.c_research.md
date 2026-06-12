# Research: sources/valgrind/memcheck/tests/linux/sigqueue.c

## Purpose
Tests Memcheck's syscall argument handling for Linux `rt_sigqueueinfo`, including the initialized fields required inside `siginfo_t`.

## Important APIs/data structures
Uses `siginfo_t`, `offsetof`, `calloc`, `getpid`, `getuid`, and direct `syscall(__NR_rt_sigqueueinfo, ...)`.

## Control flow
On normal invocation it prints selected `siginfo_t` size and field offsets, allocates a zeroed `siginfo_t`, fills signal number, code, pid, and uid, invokes `rt_sigqueueinfo` on the current process, then frees the structure.

## Dependencies
Depends on Linux syscall numbering via `<syscall.h>` and libc's `siginfo_t` layout.

## Integration points
Feeds Valgrind's syscall wrapper for `rt_sigqueueinfo`, where correct checking depends on understanding the kernel-visible portions of `siginfo_t`.

## Risks
`siginfo_t` layouts vary by architecture and libc; the file prints offsets to make expected output auditable. Signal delivery side effects are limited by using `SIGWINCH`.

## Test/build signals
Successful execution prints layout data and `Done.`; under Memcheck, unexpected uninitialized-field diagnostics would indicate overly broad syscall checking.
