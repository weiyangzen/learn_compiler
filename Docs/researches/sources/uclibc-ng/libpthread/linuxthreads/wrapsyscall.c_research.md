# Research: sources/uclibc-ng/libpthread/linuxthreads/wrapsyscall.c

## Purpose
Implements LinuxThreads weak wrappers that turn selected blocking libc/syscall functions into pthread cancellation points.

## Important APIs/Data Structures
Important macros are `CANCELABLE_SYSCALL` and `CANCELABLE_SYSCALL_VA`; wrapped APIs include file, sleep, wait, socket, and epoll operations such as `read`, `write`, `open`, `nanosleep`, `waitpid`, and `accept`.

## Control Flow
Each wrapper saves the old cancel type, switches to asynchronous cancellation, calls the matching `__libc_*` implementation, restores the old type, and returns. Variadic wrappers extract the extra argument with `va_arg`.

## Dependencies
Depends on libc internal syscall symbols, pthread cancellation APIs, syscall feature macros, and socket/epoll configuration.

## Integration Points
Linked into LinuxThreads libpthread so application calls hit cancellation-aware wrappers while libc internals can still use nonwrapped functions.

## Risks
Async cancellation windows must align with cleanup/unwind support. Variadic type mistakes or conditional syscall guard errors can miscompile or omit wrappers.

## Test/Build Signals
Build static and shared LinuxThreads libpthread; cancel threads blocked in each wrapped syscall family.
