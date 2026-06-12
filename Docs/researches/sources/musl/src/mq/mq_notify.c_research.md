# Research: sources/musl/src/mq/mq_notify.c

## Purpose
- Implements musl's `mq_notify` support for register message queue notification.
- Source shape: `.c` file with 92 lines and 2055 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `start`, `mq_notify`.
- Named structures referenced or defined: `struct args`, `struct sigevent`.
- Direct includes: `mqueue.h`, `pthread.h`, `errno.h`, `sys/socket.h`, `signal.h`, `unistd.h`, `semaphore.h`, `syscall.h`.

## Control flow
- The main path validates or reshapes public arguments, then delegates to a musl syscall wrapper and returns the kernel result through libc conventions.
- Detected flow features: conditional branches, errno updates, syscall wrapper use.
- Notable calls or callees in the body: `__syscall`, `sem_post`, `pthread_detach`, `pthread_self`, `recv`, `close`, `func`, `syscall`, `socket`, `pthread_attr_init`, `pthread_attr_setdetachstate`, `sem_init`, `sigfillset`, `pthread_sigmask`, `pthread_create`, `pthread_setcancelstate`.

## Dependencies
- `mqueue.h` provides the public POSIX/C interfaces and constants referenced here.
- `pthread.h` is included directly by this source.
- `errno.h` provides the public POSIX/C interfaces and constants referenced here.
- `sys/socket.h` provides the public POSIX/C interfaces and constants referenced here.
- `signal.h` is included directly by this source.
- `unistd.h` provides the public POSIX/C interfaces and constants referenced here.
- `semaphore.h` is included directly by this source.
- `syscall.h` is a musl-internal header used for ABI glue, helper macros, or low-level libc integration.
- Body-level dependencies/calls detected: `__syscall`, `sem_post`, `pthread_detach`, `pthread_self`, `recv`, `close`, `func`, `syscall`, `socket`, `pthread_attr_init`, `pthread_attr_setdetachstate`, `sem_init`, `sigfillset`, `pthread_sigmask`, `pthread_create`, `pthread_setcancelstate`, `sem_wait`, `sem_destroy`.

## Integration points
- Integrated with POSIX message queue APIs and kernel mq syscalls; descriptor and timeout semantics must match mqueue.h declarations.
- Symbol-level integration centers on `start`, `mq_notify`.

## Risks
- Queue descriptor, timeout, and attribute layout mismatches can break ABI compatibility with the kernel and public mqueue APIs.
- The file writes or depends on errno-visible behavior, so failure paths need exact errno preservation.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: test queue open/close/send/receive/attribute paths, including nonblocking mode and timeout edge cases.
