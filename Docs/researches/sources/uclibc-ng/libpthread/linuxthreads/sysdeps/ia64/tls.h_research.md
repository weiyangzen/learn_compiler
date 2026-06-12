# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/ia64/tls.h

## Purpose
Defines IA-64 TLS layout and initialization macros for LinuxThreads.

## Important APIs/Data Structures
Defines `dtv_t`, `tcbhead_t`, `USE_TLS`, `TLS_INIT_TCB_SIZE`, `TLS_TCB_SIZE`, `TLS_PRE_TCB_SIZE`, `TLS_DTV_AT_TP`, `INSTALL_DTV`, `INSTALL_NEW_DTV`, `GET_DTV`, `INIT_SYSINFO`, `TLS_INIT_TP`, `THREAD_DTV`, and overrides `THREAD_SELF`/`INIT_THREAD_SELF`.

## Control Flow
TLS setup initializes the DTV pointer in the TCB and maps pthread descriptors relative to IA-64's thread pointer convention, with `THREAD_SELF` adjusted from `__thread_self`.

## Dependencies
Depends on `<pt-machine.h>`, `<stdbool.h>`, `<stddef.h>`, optional `<tcb-offsets.h>`, and IA-64 TLS ABI.

## Integration Points
Used by thread initialization and dynamic TLS consumers. It must agree with `ia64/pt-machine.h` descriptor access and manager clone stack behavior.

## Risks
Offset mismatches between TCB and pthread descriptor are catastrophic. `TLS_MULTIPLE_THREADS_IN_TCB` affects libc assumptions about where multi-thread state lives.

## Test/Build Signals
IA-64 TLS builds should test `__thread` variables across pthreads, startup of initial/manager/worker threads, and DTV updates.
