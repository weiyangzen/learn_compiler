# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/fork.h

## Purpose
- Private fork handler definitions for NPTL/Linux atfork coordination.

## Important APIs/Data Structures
- Declares `struct fork_handler`, `__fork_handlers`, `__fork_generation_pointer`, `__fork_lock`, and registration helpers used by pthread_atfork/libc init.

## Control Flow
- Header-only declarations; runtime behavior is implemented by `fork.c` and registration code that manipulates the handler list and reference counters.

## Dependencies
- Depends on low-level lock initializers and atfork users in libc/libpthread.

## Integration Points
- Shared contract between fork implementation, pthread_atfork registration, and libc pthread initialization.

## Risks
- Structure layout and refcount fields must match all users; incorrect lock initialization can deadlock handler registration or fork.

## Test/Build Signals
- Signals include pthread_atfork registration/removal tests and successful linking of fork-related globals in libc/libpthread.
