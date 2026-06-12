# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/pthread/not-cancel.h

## Purpose
Defines LinuxThreads pthread-facing declarations, macros, or libc integration types for the pthread sysdeps path.

## Important APIs/Data Structures
Important APIs/data include `open_not_cancel`, `open_not_cancel_2`, `__openat_nocancel`, `__openat64_nocancel`, `openat_not_cancel`, `openat_not_cancel_3`, `openat64_not_cancel`, `openat64_not_cancel_3`, `close_not_cancel`, `close_not_cancel_no_status`, `read_not_cancel`, `write_not_cancel`, `writev_not_cancel_no_status`, `fcntl_not_cancel`.

## Control Flow
The file is primarily declarative: callers include it to obtain concrete pthread object layouts, public prototypes, libc lock/TSD wrappers, cancellation-safe syscall aliases, or cleanup macro expansion.

## Dependencies
Depends on LinuxThreads object layout, libc feature macros, internal pthread symbols, and selected sysdeps headers.

## Integration Points
Integrated into public pthread headers and libc/libpthread internal implementation code.

## Risks
These headers are ABI and macro sensitive. Changing layouts, constants, or wrapper semantics can break static initializers, binary compatibility, or cancellation behavior.

## Test/Build Signals
Build LinuxThreads and compile representative pthread users; test lifecycle, synchronization, cleanup, TSD, and cancellation behavior.
