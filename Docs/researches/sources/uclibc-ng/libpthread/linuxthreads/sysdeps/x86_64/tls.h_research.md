# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/x86_64/tls.h

## Purpose
Defines or satisfies TLS support for the LinuxThreads `x86_64` sysdeps path.

## Important APIs/Data Structures
Important TLS symbols include `_TLS_H`, `USE_TLS`, `TLS_INIT_TCB_SIZE`, `TLS_INIT_TCB_ALIGN`, `TLS_TCB_SIZE`, `TLS_TCB_ALIGN`, `TLS_TCB_AT_TP`, `INSTALL_DTV`, `INSTALL_NEW_DTV`, `GET_DTV`, `TLS_INIT_TP`, `TLS_INIT_TP_EXPENSIVE`, `THREAD_DTV`, `dtv`. Architecture-specific variants define TCB/DTV structures and `THREAD_SELF` style accessors; the generic pthread file is a placeholder include contract.

## Control Flow
Thread startup initializes TLS/TCB state, then pthread and libc code access current-thread descriptor fields and dynamic TLS vectors through the macros. Placeholder variants have no runtime body.

## Dependencies
Depends on architecture TLS ABI, dynamic loader TLS layout, pthread descriptor placement, and sysdeps include-path selection.

## Integration Points
Integrated with thread creation, errno, cancellation state, TSD, and dynamically loaded TLS modules.

## Risks
Wrong TCB offsets, DTV layout, or accidental selection of a placeholder header breaks per-thread state globally for that target.

## Test/Build Signals
Build the target with TLS enabled where applicable; test `__thread`, errno isolation, cancellation, and dynamically loaded TLS.
