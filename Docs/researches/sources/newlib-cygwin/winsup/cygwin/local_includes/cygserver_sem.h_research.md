# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/cygserver_sem.h

## Purpose

`cygserver_sem.h` declares the cygserver request wrapper for SysV semaphore operations. It serializes `semctl`, `semget`, and `semop` arguments with process IPC identity through the common cygserver transport.

## Important APIs and Data Structures

- `client_request_sem::semop_t` selects `SEMOP_semctl`, `SEMOP_semget`, or `SEMOP_semop`.
- The input union holds a `proc ipcblk` plus one of `semctl_args`, `semget_args`, or `semop_args`.
- The output union returns an integer result.
- Client-side constructors correspond to `semctl`, `semget`, and `semop`.
- Server-side declarations include `seminit()`, `semunload()`, `semexit_myhook()`, `semctl()`, `semget()`, and `semop()`.

## Control Flow

Client syscall wrappers create a typed semaphore request, populate IPC identity, call `make_request()`, and read `retval()`. Server-side `serve()` dispatches by operation code to the SysV semaphore implementation and writes the integer result into the reply.

## Dependencies

The header depends on `<sys/sysproto.h>`, `<cygwin/sem.h>`, `cygserver.h`, `cygserver_ipc.h`, and server-side process-cache and transport types.

## Integration Points

It connects Cygwin semaphore syscalls to cygserver-managed semaphore sets. `semexit_myhook()` integrates process exit cleanup with server-side IPC state so undo operations and ownership can be reconciled when a client exits.

## Risks

Semaphore operations are permission-sensitive and often blocking, so stale credentials or missing signal-event propagation can cause security bugs or uninterruptible waits. `union semun *` and `struct sembuf *` arguments require careful marshalling. Exit hooks must run reliably to avoid persistent semaphore state leaks.

## Test and Build Signals

Build signals include correct availability of SysV semaphore argument structs in both build modes. Runtime signals include `semget` creation/lookup, `semctl` metadata and removal, `semop` blocking and wakeup behavior, SEM_UNDO cleanup on process exit, signal interruption, and clean subsystem unload.
