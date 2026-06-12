# Research: sources/uclibc-ng/libpthread/linuxthreads_db/proc_service.h

## Purpose
Defines the process-service callback interface supplied by debuggers to `libthread_db`.

## Important APIs/Data Structures
Important APIs include `ps_pdread`, `ps_pdwrite`, `ps_ptread`, `ps_ptwrite`, `ps_pglobal_lookup`, register get/set callbacks, `ps_getpid`, process stop/continue, and LWP stop/continue functions.

## Control Flow
`libthread_db` calls these callbacks to read/write inferior memory, resolve libpthread symbols, access LWP registers, and control execution. Return values are mapped from `ps_err_e` to thread-db status codes.

## Dependencies
Depends on procfs register types, process IDs, LWP IDs, and a debugger-defined `struct ps_prochandle`.

## Integration Points
Lower transport layer between GDB-like debuggers and LinuxThreads-specific thread-db logic.

## Risks
Partial memory transfers, wrong address spaces, or stale LWP IDs produce incorrect thread state. Error reporting is intentionally small and can hide root causes.

## Test/Build Signals
Compile debugger integrations with this header and run attach tests that enumerate threads, read TLS/TSD, and get/set registers.
