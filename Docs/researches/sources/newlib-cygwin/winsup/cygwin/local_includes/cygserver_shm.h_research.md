# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/cygserver_shm.h

## Purpose

`cygserver_shm.h` declares the cygserver request wrapper for SysV shared-memory operations. It serializes `shmat`, `shmctl`, `shmdt`, `shmget`, and fork fixup requests, returning both mapped addresses and backing objects when needed.

## Important APIs and Data Structures

- `client_request_shm::shmop_t` selects `SHMOP_shmat`, `SHMOP_shmctl`, `SHMOP_shmdt`, `SHMOP_shmget`, or `SHMOP_shmfork`.
- The input block contains `proc ipcblk` and fields for `shmat_args`, `shmctl_args`, `shmdt_args`, `shmget_args`, and fork-time `proc` data.
- The output block returns either integer status or `vm_offset_t ptr`, plus `vm_object_t obj`.
- Client-side constructors map to each shared-memory operation and fork fixup.
- Server-side declarations include `shminit()`, `shmunload()`, `shmexit_myhook()`, `cygwin_shmfork_myhook()`, and operation handlers.

## Control Flow

Client shared-memory syscalls create a request, send it to cygserver, and read either `retval()`, `ptrval()`, or `objval()`. Server-side dispatch manages global shared-memory segments and per-process mapping state. Fork paths use `SHMOP_shmfork` and `cygwin_shmfork_myhook()` to reproduce mapping metadata for the child process.

## Dependencies

The header depends on `<sys/sysproto.h>`, `<cygwin/shm.h>`, `cygserver.h`, `cygserver_ipc.h`, and VM abstractions such as `vm_offset_t`, `vm_object_t`, and `vmspace`.

## Integration Points

It integrates Cygwin's SysV shared-memory API with cygserver's cross-process segment registry and with fork/exit hooks. It shares `proc` identity and `vmspace` state from `cygserver_ipc.h`.

## Risks

Shared memory has complex lifetime semantics: attach, detach, fork inheritance, segment removal, and process exit must all update server-side mapping state correctly. Pointer-sized return values must be marshalled safely across client/server bitness assumptions. Cleanup failures can leak mappings or leave stale segment metadata.

## Test and Build Signals

Build signals include successful compilation of client and server branches with shared-memory syscall structs. Runtime signals include correct `shmget`, `shmat`, `shmdt`, `shmctl` behavior; mapping preservation after fork; cleanup on process exit; permission enforcement; and no leaked VM objects after unload.
