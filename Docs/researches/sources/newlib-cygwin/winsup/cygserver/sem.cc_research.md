# Research: sources/newlib-cygwin/winsup/cygserver/sem.cc

## Purpose
`sem.cc` is the cygserver request adapter for System V semaphore operations. It validates requests, maps client identity, associates the request with a tracked client process, and delegates to the BSD-derived implementation in `sysv_sem.cc`.

## Important APIs/Data Structures
The file implements `client_request_sem::client_request_sem` and `client_request_sem::serve`. Request input includes an IPC block, a semaphore operation discriminator, and argument structs for `semctl`, `semget`, or `semop`. Output is a single integer return value.

## Control Flow
`serve` rejects wrong request body sizes. If semaphore support is disabled, it returns `ENOSYS` and `-1`. Otherwise it acquires a cached `process`, impersonates the named-pipe client, adjusts identity data, reverts back to server identity, releases the process object, constructs a `thread td`, and switches on `SEMOP_semctl`, `SEMOP_semget`, or `SEMOP_semop`. It frees the adjusted identity group list, places the syscall-style error in the header, stores `td.td_retval[0]` in output, and sends the output body.

## Dependencies
Dependencies include `cygserver.h`, `process.h`, `transport.h`, `cygserver_ipc.h`, and `cygserver_sem.h`. It calls `semctl`, `semget`, and `semop` supplied by `sysv_sem.cc`.

## Integration Points
This adapter is selected for `CYGSERVER_REQUEST_SEM`. It is the bridge between Cygwin DLL semaphore wrappers and cygserver's process-aware semaphore tables and undo handling.

## Risks
The release-before-dispatch pattern relies on the System V layer performing its own synchronization and process cleanup registration. Identity adjustment must run under impersonation, but the kernel-style code runs after reverting. Disabled support must still return ABI-compatible output.

## Test/Build Signals
Test signals include `semget`, `semctl`, `semop`, `SEM_UNDO`, blocked semaphore waits, signal interruption, and disabled semaphore support returning `ENOSYS`.
