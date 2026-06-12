# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/cygserver_ipc.h

## Purpose

`cygserver_ipc.h` defines the process and thread context blocks shared by cygserver IPC subsystems. It supplies the client-side helper that fills process identity data and the server-side wrappers that expose process data and return values to SysV IPC implementations.

## Important APIs and Data Structures

- `vmspace` holds shared-memory mapping state through `shmmap_state *vm_shm`; `vm_map` is present but unused.
- `proc` carries Cygwin PID, Windows PID, effective UID/GID, supplementary group metadata, administrator status, VM-space pointer, and a `signal_arrived` event handle.
- `ipc_set_proc_info()` fills a `proc` from the current Cygwin process when compiled inside the Cygwin DLL.
- Server-side `ipc_retval` stores return values as `int`, `ssize_t`, `size_t`, `vm_offset_t`, or `vm_object_t`.
- Server-side `thread` binds a `process`, a `proc` IPC block, duplicated signal state, and two return-value slots.

## Control Flow

Before making an IPC request, client code initializes a `proc` with current PID, Windows PID, effective credentials, and the current TLS signal event unless running in a fork path. Server code wraps that block in a `thread`, duplicates the signal event, runs the IPC operation, stores return values in `td_retval`, and closes duplicated signal state when the wrapper is destroyed.

## Dependencies

The header depends on POSIX IDs, Windows `DWORD`/`HANDLE`, Cygwin `sigproc.h` and `_my_tls` for client-side signal events, and server-side `process`, `shmmap_state`, `vm_offset_t`, and `vm_object_t` types.

## Integration Points

This file is included by SysV message queue, semaphore, and shared-memory request headers. It is the common bridge between Cygwin client credentials/signals and cygserver's process-cache-backed IPC implementations.

## Risks

Credential fields must represent effective credentials at request time or IPC permission checks become wrong. The signal event handle must be duplicated and closed correctly across process boundaries. The union-based return wrapper relies on compatible sizes and correct operator selection, so type mistakes can silently corrupt IPC return values.

## Test and Build Signals

Build signals include both client and server branches compiling with their different dependencies. Runtime signals include correct IPC permission decisions by UID/GID, successful signal interruption of blocking IPC calls, no leaked duplicated signal handles, and correct shared-memory return pointer/object propagation.
