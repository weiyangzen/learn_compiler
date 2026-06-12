# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/gettid.c

## Purpose
- Linux `gettid` wrapper returning the kernel thread id for the current thread.

## Important APIs/Data Structures
- Defines `pid_t gettid(void)` using `INTERNAL_SYSCALL(gettid)`.

## Control Flow
- Executes a zero-argument internal syscall and returns the result directly.

## Dependencies
- Depends on `<unistd.h>`, TLS/sysdep syscall macros, and `__NR_gettid` availability.

## Integration Points
- Useful to pthread internals and callers that need kernel TIDs distinct from process IDs.

## Risks
- No error handling is expected; missing syscall definitions or namespace conflicts with libc headers are the main build risks.

## Test/Build Signals
- Signals include build coverage and runtime comparison that `gettid()` matches the thread's kernel TID and differs across threads.
