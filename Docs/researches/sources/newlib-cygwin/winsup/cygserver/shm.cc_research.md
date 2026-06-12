# Research: sources/newlib-cygwin/winsup/cygserver/shm.cc

## Purpose
`shm.cc` is the cygserver request adapter for System V shared memory operations. It validates request packets, maps client identity, connects requests to the process cache, and delegates to the BSD-derived shared-memory implementation in `sysv_shm.cc`.

## Important APIs/Data Structures
The file implements `client_request_shm::client_request_shm` and `client_request_shm::serve`. Request input includes `ipcblk`, a `shmop` discriminator, and operation-specific args for `shmat`, `shmctl`, `shmdt`, `shmget`, and Cygwin fork handling. Output can contain a pointer-sized attach result, integer return value, and for `shmget` a duplicated VM object handle.

## Control Flow
`serve` rejects bad body sizes and returns `ENOSYS` if shared memory support is disabled. It acquires the client process, impersonates and adjusts identity, reverts to self, releases the process, constructs `thread td`, and dispatches by `shmop`. Attach and detach operations ensure `ipc_p_vmspace` exists; fork calls `cygwin_shmfork_myhook`. After dispatch, it frees identity group data, records the error code, maps return values to the response union, and sends the output body.

## Dependencies
Dependencies include `cygserver.h`, `process.h`, `transport.h`, `cygserver_ipc.h`, and `cygserver_shm.h`. It calls `shmat`, `shmctl`, `shmdt`, `shmget`, and `cygwin_shmfork_myhook`.

## Integration Points
The adapter is selected by `CYGSERVER_REQUEST_SHM`. It is the user/server boundary for shared segment metadata and process VM-space bookkeeping, while the actual mapping in Cygwin is coordinated through returned handles and addresses.

## Risks
Return-value encoding varies by operation, so client and server headers must stay in lockstep. Shared memory fork/exit semantics depend on process cleanup hooks being registered. Disabled support must preserve expected pointer-vs-integer failure values.

## Test/Build Signals
Runtime signals include `shmget`, `shmat`, `shmdt`, `shmctl`, fork inheritance, process exit cleanup, and disabled shared-memory support.
