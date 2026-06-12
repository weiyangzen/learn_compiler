# Research: sources/uclibc-ng/libpthread/nptl/pthreadP.h

## Purpose
Central private NPTL header for uClibc-ng libpthread. It defines mutex type encodings, robust futex constants, cancellation helpers, hidden globals, internal prototypes, and alias/control macros that bind the pthread implementation together.

## Important APIs/Data Structures
Important definitions include `PTHREAD_MUTEX_TYPE`, `PTHREAD_MUTEX_PSHARED`, robust mutex state cookies, priority ceiling masks, mutex attribute flag masks, `FUTEX_WAITERS`, `FUTEX_OWNER_DIED`, `CANCELLATION_P`, `__do_cancel`, `CANCEL_ASYNC`, `CANCEL_RESET`, and prototypes for thread lifecycle, mutex, rwlock, condvar, TSD, atfork, cancellation, and cleanup internals.

## Control Flow
The header has no runtime control flow except inline `__do_cancel`, which sets `EXITING_BIT` and unwinds through the current cleanup jump buffer. Compile-time flow selects libc/libpthread/librt cancellation symbols and shared/static alias behavior based on build macros.

## Dependencies
Depends on public `pthread.h`, `descr.h`, TLS helpers, low-level locks, internal type definitions, atomics, kernel features, errno, and internal signal definitions. It is included by nearly every listed implementation file.

## Integration Points
Acts as the private ABI contract across this subset. Mutex, condvar, rwlock, cancellation, TSD, stack allocation, debugger hooks, and libc integration all share the encodings and prototypes declared here.

## Risks
Any change to bit encodings, masks, hidden prototypes, or inline cancellation behavior has broad ABI and concurrency impact. The file intentionally exposes internal layouts, so mismatches with public opaque object sizes or architecture TLS definitions can break the whole library.

## Test/Build Signals
Build signals are clean inclusion from all NPTL translation units and no symbol visibility regressions. Runtime signals are broad pthread test-suite coverage, especially cancellation, robust/PI/PP mutexes, TSD destructors, and static linking requirements.
