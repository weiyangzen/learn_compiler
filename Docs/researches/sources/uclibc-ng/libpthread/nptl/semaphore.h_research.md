# Research: sources/uclibc-ng/libpthread/nptl/semaphore.h

## Purpose
This public header declares the POSIX semaphore API used by applications and by the NPTL semaphore implementation. It exposes the `sem_t` type from the platform bits header and function prototypes for unnamed and named semaphore operations.

## Important APIs/Data Structures
- Includes `features.h`, `sys/types.h`, optional `time.h` support for `struct timespec`, and `bits/semaphore.h` for `sem_t`.
- Declares `sem_init`, `sem_destroy`, `sem_open`, `sem_close`, `sem_unlink`, `sem_wait`, `sem_timedwait`, `sem_trywait`, `sem_post`, and `sem_getvalue`.
- Uses `__BEGIN_DECLS`/`__END_DECLS` and throw annotations such as `__THROW` and `__THROWNL`.

## Control Flow
- This header has no runtime control flow; preprocessing conditionally exposes `sem_timedwait` when `__USE_XOPEN2K` is enabled.
- The include guard `_SEMAPHORE_H` prevents duplicate declarations.

## Dependencies
- Depends on feature-test macros to choose the visible API surface.
- Depends on `bits/semaphore.h` for the ABI layout of `sem_t`.
- The implementation files in this group provide named semaphore behavior for `sem_open` and `sem_unlink`.

## Integration Points
- Application code includes this header to call the semaphore APIs.
- `sem_open.c`, `sem_unlink.c`, and `semaphoreP.h` include it to share the same public declarations and `sem_t` definition.
- `sem_wait` and `sem_timedwait` are explicitly cancellation points and therefore lack `__THROW`.

## Risks
- Changing prototypes, feature guards, or throw annotations can break ABI/API compatibility.
- `sem_t` layout is delegated to `bits/semaphore.h`; implementation code must not assume a layout inconsistent with that bits header.

## Test/Build Signals
- Compile tests should cover C and C++ inclusion, XOPEN2K on/off, and all declared prototypes.
- ABI checks should confirm named semaphore functions match the definitions in the implementation objects.
