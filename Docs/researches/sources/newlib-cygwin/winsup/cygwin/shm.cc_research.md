# Research: sources/newlib-cygwin/winsup/cygwin/shm.cc

## Purpose
This file implements the Cygwin DLL side of XSI System V shared memory. It delegates segment creation/control bookkeeping to cygserver while maintaining per-process mappings, duplicated section handles, attachment lists, and fork-time remapping.

## Important APIs/data structures
- Exported APIs: `shmat`, `shmctl`, `shmdt`, and `shmget`.
- Internal API: `fixup_shms_after_fork`.
- `client_request_shm` constructors represent `SHMOP_shmat`, `SHMOP_shmctl`, `SHMOP_shmdt`, `SHMOP_shmget`, and `SHMOP_shmfork`.
- `shm_shmid_list` maps a `shmid` to a Windows section handle (`vm_object_t hdl`), segment size, and local reference count.
- `shm_attached_list` tracks each attached view pointer, parent `shm_shmid_list`, and access flags.
- Global SLISTs are protected by an SRW lock via `SLIST_LOCK`/`SLIST_UNLOCK`.

## Control flow
`shmget` allocates a local entry, asks cygserver for a segment ID and section handle, de-duplicates already-known IDs, obtains segment size via `IPC_STAT` when possible, and inserts the handle into `ssh_list`.

`shmat` first finds or lazily discovers the local `shmid` entry, increments its reference count to keep it alive across unlocked work, validates requested address alignment, allocates an attachment record, reserves/chooses memory through `mmap_alloc`, maps the section with `NtMapViewOfSection`, asks cygserver to record the attach, and inserts an attached-view record.

`shmdt` asks cygserver to detach, removes the matching local attachment, unmaps the view, decrements the parent reference count, and closes/deletes the parent entry when no longer referenced. `shmctl(IPC_RMID)` asks cygserver to remove the segment and locally closes/removes the handle only if no attachment keeps it referenced. `fixup_shms_after_fork` asks cygserver for fork metadata and remaps every inherited attached view at the same address in the child.

## Dependencies
The file depends on cygserver shared-memory definitions, Cygwin process identity (`pinfo`, `myself`), signal/proc metadata helpers, Windows NT section APIs, `mmap_alloc`, `wincap.allocation_granularity`, and SRW locks.

## Integration points
Cygserver is the authoritative System V IPC manager. The local lists bridge cygserver segment IDs to Windows section handles and mapped addresses inside the current process. Fork integration depends on `fixup_shms_after_fork` being called in the child path. Memory mapping behavior integrates with the mmap allocator and Windows allocation granularity through `SHMLBA`.

## Risks
The local reference counter is updated outside the lock in some error paths after an early increment, so changes must preserve the lifetime assumptions documented in `shmat`. Address-specific mapping is strict: failure to remap at the same address after fork is fatal. `IPC_RMID` cleanup must not close a section handle still referenced by attachments. Server ABI, handle duplication, and exact pointer values must remain synchronized with cygserver.

## Test/build signals
Tests should cover `shmget` create/open, duplicate local `shmget`, attach read-write/read-only, attach at aligned and unaligned addresses, detach, `IPC_STAT`, `IPC_RMID` before and after detach, fork inheritance, attach to a segment first created in another process, and cygserver error paths. Build signals include correct `cygserver_shm.h`, NT section declarations, and `mmap_alloc` availability.
