# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/microblaze/fork.c

## Purpose
- Architecture-specific `fork` adapter for microblaze; it defines `ARCH_FORK()` then includes the shared Linux NPTL fork implementation.

## Important APIs/Data Structures
- Provides the `ARCH_FORK()` macro when local code is present, usually invoking `clone` with `SIGCHLD` plus `CLONE_CHILD_SETTID`/`CLONE_CHILD_CLEARTID` semantics and TLS thread-id storage.

## Control Flow
- Architecture macro expansion supplies the raw syscall, while shared `../fork.c` handles atfork handlers, stdio locks, and parent/child cleanup.

## Dependencies
- Depends on `sched.h`, `signal.h`, `sysdep.h`, `tls.h`, and the shared fork implementation; forwarding files depend entirely on the included target.

## Integration Points
- Links libc `fork` for this architecture and must cooperate with `pthread_atfork`, TLS TID fields, and futex wake-on-exit behavior.

## Risks
- Wrong clone flags or child TID address break child thread identity and can deadlock fork handlers or join/wait paths.

## Test/Build Signals
- Signals include fork/atfork tests in multi-threaded programs, stdio lock reset checks, and architecture syscall ABI build coverage.
