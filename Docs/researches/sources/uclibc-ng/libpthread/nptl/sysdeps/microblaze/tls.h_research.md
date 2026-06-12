# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/microblaze/tls.h

## Purpose
This `microblaze` TLS header defines the thread pointer, TCB, DTV, and `THREAD_SELF` access contract for NPTL. It is the architecture bridge between compiler TLS models, libc TLS allocation, and pthread's per-thread descriptor.

## Important APIs/Data Structures
- Key macros in this file: `_TLS_H`, `HAVE_TLS_SUPPORT`, `HAVE___THREAD`, `HAVE_TLS_MODEL_ATTRIBUTE`, `USE_TLS`, `TLS_DTV_AT_TP`, `READ_THREAD_POINTER`, `TLS_INIT_TCB_SIZE`, `TLS_INIT_TCB_ALIGN`, `TLS_TCB_SIZE`, `TLS_PRE_TCB_SIZE`, `TLS_TCB_ALIGN`.
- Common layout macros include `TLS_TCB_AT_TP` or `TLS_DTV_AT_TP`, `TLS_INIT_TCB_SIZE`, `TLS_TCB_SIZE`, `TLS_PRE_TCB_SIZE`, `TLS_TCB_ALIGN`, `INSTALL_DTV`, `GET_DTV`, `TLS_INIT_TP`, and `THREAD_SELF` where defined.
- The header works with `tcbhead_t`, `dtv_t`, and pthread descriptor/header fields used for stack guards, pointer guards, and gscope flags.

## Control Flow
- Runtime flow is macro-expanded: TLS setup allocates memory, installs a DTV, calls `TLS_INIT_TP`, and later code reads the current descriptor via `THREAD_SELF`.
- Guard and gscope helper macros read/write fields through the architecture's current-thread access method.

## Dependencies
- Depends on architecture registers or system calls used to read/write the thread pointer.
- Depends on `descr.h`/pthread descriptor layout and on generic TLS code that calls these macros.
- Uses low-level futex and atomic helpers for gscope flag transitions where those macros are present.

## Integration Points
- Consumed by `generic/libc-tls.c`, `generic/dl-tls.c`, and architecture `libc-tls.c` files.
- Must agree with `microblaze/dl-tls.h` on offsets and `__tls_get_addr` behavior.
- Used by thread debugging support through constants that describe how to compute `THREAD_SELF`.

## Risks
- A mismatch between `TLS_TCB_AT_TP`/`TLS_DTV_AT_TP` and allocation code corrupts DTV or pthread descriptor access.
- Thread-pointer setup is often privileged or ABI-specific; failure paths can abort startup.
- Subtle offset changes can break libthread_db/debugger assumptions and per-thread guards.

## Test/Build Signals
- Build static and shared TLS programs for `microblaze` and run multi-thread `__thread` isolation tests.
- Validate pthread creation, cancellation, stack guard access, and dynamic TLS module access when supported.
