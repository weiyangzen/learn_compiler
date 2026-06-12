# Research: sources/uclibc-ng/include/cancel.h

## Purpose
This internal header defines naming and wrapper macros for cancellable syscall implementations across uClibc threading models.

## Important APIs/Data Structures
Key macros include `__NC(name) for __name_nocancel`, `__NC_OLD(name) for __libc_name`, `prototype helpers`, `CANCELLABLE_SYSCALL`, `lt_strong_alias`, `lt_libc_hidden`, `and LIBC_CANCEL_HANDLED`. Behavior differs for NPTL-like threads, LinuxThreads, and single-thread builds.

## Control Flow
Under newer threads, generated wrappers check `SINGLE_THREAD_P`, enable asynchronous cancellation with `LIBC_CANCEL_ASYNC`, call the nocancel implementation, reset cancellation, and return. Other threading modes use aliases instead of wrappers.

## Dependencies
It depends on `<features.h>`, uClibc thread configuration macros, alias/visibility macros, and `<sysdep-cancel.h>` for new-thread cancellation primitives.

## Integration Points
Libc syscall wrapper source files include this to expose public cancellable functions while retaining private nocancel implementations.

## Risks
Using the wrong macro for a function can create incorrect cancellation behavior or missing aliases for libpthread. The header is internal and assumes uClibc symbol visibility infrastructure.

## Test/Build Signals
Threaded builds should produce weak public symbols and hidden nocancel symbols as intended; cancellation tests should verify cancellation points only occur in wrapped functions.
