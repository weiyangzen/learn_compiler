# Research: sources/uclibc-ng/libpthread/nptl/pthread_cancel.c

## Purpose
Implements cancellation request delivery to another thread by setting cancellation bits and optionally sending the internal cancellation signal for asynchronous cancellation.

## Important APIs/Data Structures
Exports `pthread_cancel`; works on `struct pthread.cancelhandling`, `tid`, and internal `SIGCANCEL`. Requires `pthread_create` in static builds.

## Control Flow
It validates the thread descriptor, initializes cancellation support for shared builds, atomically sets `CANCELING` and `CANCELED` bits, and if cancellation is enabled/asynchronous it first marks cancellation in progress then sends `tgkill(getpid(), tid, SIGCANCEL)`. Deferred cancellation relies on later cancellation points observing the bits.

## Dependencies
Depends on `pthreadP.h`, atomics, sysdep syscall wrappers, internal signals, kernel feature macros, and `pthread_cancel_init` in shared builds.

## Integration Points
Pairs with the `SIGCANCEL` handler installed by `init.c`, `pthread_testcancel`, setcancelstate/type, and cancellation-point wrappers from `libc-cancellation.c`.

## Risks
Atomic bit transitions must not lose concurrent state changes. Signal delivery uses TID and process ID assumptions and must reject invalid descriptors. Async cancellation is especially sensitive to handler setup.

## Test/Build Signals
Tests should cover deferred cancellation at cancellation points, asynchronous cancellation, canceling already canceled threads, invalid handles `ESRCH`, and cancellation races during exit.
