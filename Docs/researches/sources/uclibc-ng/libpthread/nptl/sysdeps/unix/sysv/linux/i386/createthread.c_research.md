# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/i386/createthread.c

## Purpose
- Architecture adapter for NPTL thread creation on i386; it defines TLS setup details and includes the shared pthread thread creation engine.

## Important APIs/Data Structures
- Defines `TLS_VALUE`, commonly `(pd + 1)` or an architecture-specific TLS descriptor pointer, for the shared create-thread code.
- Defines `PREPARE_CREATE` to construct architecture-specific user descriptor/TLS state before clone.

## Control Flow
- Preprocessor setup happens first, then the shared implementation is compiled in this architecture context.

## Dependencies
- Depends on TLS layout, clone ABI, `struct pthread`, and the shared create-thread implementation.

## Integration Points
- Provides the architecture-specific bridge used by `pthread_create` to pass the correct TLS pointer into `clone`.

## Risks
- TLS pointer mistakes produce early crashes, wrong thread-local storage, or broken cancellation/errno state; i386 descriptor setup is especially ABI-sensitive.

## Test/Build Signals
- Signals include successful libpthread build plus pthread_create/join, TLS variable, errno, cancellation, and thread-destructor tests on the target architecture.
