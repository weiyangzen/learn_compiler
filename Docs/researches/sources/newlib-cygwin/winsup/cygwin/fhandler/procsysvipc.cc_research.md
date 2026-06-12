# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/procsysvipc.cc

## Purpose

This file implements `/proc/sysvipc` for Cygwin. It exposes System V IPC summary pseudo-files for message queues, semaphore sets, and shared memory segments, using Linux-like table formats under `msg`, `sem`, and `shm`.

The entries are available only when Cygwin's cygserver is running, because SysV IPC state is coordinated through cygserver.

## Important APIs and Data Structures

- `procsysvipc_tab[]` defines `/proc/sysvipc` entries: `.`, `..`, `msg`, `sem`, and `shm`.
- `fhandler_procsysvipc::exists()`, `fstat()`, `readdir()`, `open()`, and `fill_filebuf()` implement table-driven virtual file access.
- `format_procsysvipc_msg`, `format_procsysvipc_sem`, and `format_procsysvipc_shm` format IPC state into proc-style tables.
- SysV IPC structures used include `msginfo`, `msqid_ds`, `seminfo`, `semid_ds`, `shminfo`, and `shmid_ds`.
- `IXSEQ_TO_IPCID` converts an array index plus sequence metadata into the public IPC id printed in the tables.

## Control Flow

Path classification skips the `/proc` prefix and the `sysvipc` component. Bare `/proc/sysvipc` is reported as the root directory. For file entries, `exists` calls `cygserver_init()` and hides the file if `cygserver_running != CYGSERVER_OK`.

`readdir` similarly initializes cygserver and stops exposing entries if cygserver is not available. `open` follows the same virtual proc pattern as other table-driven handlers: directories become `diropen`, writes and creates are rejected with Linux-like errors, valid files set `fileid`, fill `filebuf`, and set binary read mode.

The message formatter calls `msgctl(..., IPC_INFO, ...)` to get limits and then fetches the message queue array. It prints active queues where `msg_qbytes != 0`. The semaphore formatter calls `semctl(..., IPC_INFO, ...)` and prints allocated sets where `SEM_ALLOC` is set. The shared memory formatter calls `shmctl(..., IPC_INFO, ...)` and prints entries whose permission mode indicates allocation.

## Dependencies

- Cygwin cygserver integration: `cygserver_init()` and `cygserver_running`.
- SysV IPC APIs and kernel-visible structures from `<sys/ipc.h>`, `<sys/msg.h>`, `<sys/sem.h>`, and `<sys/shm.h>`.
- Cygwin virtual proc infrastructure: `fhandler_proc`, `fhandler_virtual`, `virt_tab_search`, `virt_ftype_to_dtype`, and `filebuf` management.
- Standard allocation and formatting routines: `malloc`, `free`, `sprintf`, `memcpy`, and `crealloc_abort`.

## Integration Points

- `/proc` root routing in `proc.cc` delegates `/proc/sysvipc` to `FH_PROCSYSVIPC`.
- The visible file set reflects cygserver availability, so process startup and service management influence procfs contents.
- Output format is intended for Linux-compatible tools that inspect `/proc/sysvipc/msg`, `/proc/sysvipc/sem`, and `/proc/sysvipc/shm`.

## Risks

- The handler hides IPC files when cygserver is unavailable; callers may see entries disappear depending on service state.
- Formatter buffer sizing uses fixed per-entry estimates based on expected table widths. Field growth or type width changes would require revisiting these constants.
- IPC state can change between the initial `IPC_INFO` query and the second query that fills the arrays.
- The formatter functions return empty output on allocation failure rather than explicit errors, which can make resource failures look like no IPC objects.
- `open` sets `pid = atoi(path)` even though `/proc/sysvipc` paths are not pid paths; it appears harmless but is inherited structure from other proc handlers.

## Test and Build Signals

- Build coverage should include cygserver headers and SysV IPC structures with `_KERNEL` definitions enabled as expected by this file.
- Directory tests should verify `/proc/sysvipc` behavior with cygserver running and not running.
- File tests should read `msg`, `sem`, and `shm`, validating headers and row shapes.
- IPC lifecycle tests should create a message queue, semaphore set, and shared memory segment, then confirm each appears in the corresponding pseudo-file.
- Error-path tests should cover write rejection, unknown entry `ENOENT`, create attempts returning read-only filesystem behavior, and cygserver-unavailable hiding.
