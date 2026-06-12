# Research: sources/newlib-cygwin/newlib/libc/include/sys/_pthreadtypes.h

## Purpose
This header defines the concrete pthread object and attribute types used by Newlib's pthread API.

## Important APIs/data structures
It defines `pthread_t`, `pthread_attr_t`, mutex/condition/key/once types, static initializer backing macros, optional barrier, spinlock, and rwlock types, and constants for scope, inheritance, detach state, process sharing, priority protocols, and mutex kinds.

## Control flow
The main thread types appear when `_POSIX_THREADS` or POSIX 1995 visibility is enabled. Optional type families are gated by `_POSIX_BARRIERS`, `_POSIX_SPIN_LOCKS`, `_POSIX_READER_WRITER_LOCKS`, and priority/process-shared feature macros. `__XMK__` has alternate representations.

## Dependencies
It includes `<sys/sched.h>` for `struct sched_param` used inside `pthread_attr_t`.

## Integration points
`pthread.h` consumes these typedefs for all function prototypes. Static initializer macros must match pthread implementation expectations.

## Risks
The type layouts are ABI-visible to user code. Changing field order, sizes, or initializer constants can break binary compatibility and static initialization.

## Test/build signals
Compile tests should check all pthread object declarations and static initializers. Runtime pthread tests validate that initialized objects are accepted by the implementation.
