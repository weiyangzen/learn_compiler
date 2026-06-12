# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/pthread/tls.h

## Purpose
Defines or satisfies TLS support for the LinuxThreads `pthread` sysdeps path.

## Important APIs/Data Structures
Important TLS symbols include No exported symbol is defined; the file contributes include compatibility, documentation, or build wiring.. Architecture-specific variants define TCB/DTV structures and `THREAD_SELF` style accessors; the generic pthread file is a placeholder include contract.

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
