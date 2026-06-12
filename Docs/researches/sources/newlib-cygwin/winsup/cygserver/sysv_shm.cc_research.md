# Research: sources/newlib-cygwin/winsup/cygserver/sysv_shm.cc

## Purpose
`sysv_shm.cc` implements System V shared-memory metadata and lifecycle management inside cygserver. It is derived from BSD kernel code and adapted so Cygwin can coordinate shared memory IDs, permissions, attach bookkeeping, fork inheritance, and object-handle duplication.

## Important APIs/Data Structures
Public entry points include `shminit`, `shmunload`, `shmget`, `shmat`, `kern_shmat`, `shmdt`, `shmctl`, `kern_shmctl`, `shmexit_myhook`, and Cygwin `cygwin_shmfork_myhook`. Important structures are `struct shm_handle`, `struct shmmap_state`, global `shminfo`, `shmsegs`, and counters `shm_last_free`, `shm_nused`, `shm_committed`, `shmalloced`, and `shm_nattch`.

## Control Flow
`shminit` reads tunables, allocates `shmsegs`, marks each segment free, and initializes counters. `shmget` searches by key or Cygwin's `IPC_KEY_IS_SHMID`, returns an existing segment after permission/size checks, or allocates a segment. Allocation marks the segment as allocated-but-removed while memory/object allocation may sleep, creates a VM object, fills ownership and size metadata, wakes waiters, and returns both IPC ID and duplicated object handle. `shmat` creates per-process mapping state if needed, validates permissions, records the attach address supplied by the Cygwin DLL, and increments attach counters. `shmdt` finds the mapping by address and deletes it. `shmctl` handles info/stat/set/remove commands. Exit and fork hooks copy or release per-process mapping state.

## Dependencies
The file depends on `woutsup.h`, `cygserver.h`, `process.h`, `cygserver_ipc.h`, BSD IPC/shm headers, VM adapter helpers such as `vm_pager_allocate`, `vm_object_duplicate`, `vm_object_deallocate`, `ipcperm`, `copyin`, `copyout`, `Giant`, and `wakeup`.

## Integration Points
`shm.cc` dispatches wire-level requests here. Cygwin-side memory mapping supplies aligned addresses and consumes returned object handles. `process_cache` cleanup calls `shmexit_myhook`, and fork support calls `cygwin_shmfork_myhook`.

## Risks
The Cygwin adaptation assumes actual mapping alignment checks happen in the DLL, not in cygserver. Allocation uses temporary `SHMSEG_REMOVED` state to serialize same-key creation, so wakeup paths are important. Segment removal can defer deallocation while attachments remain, making attach counts and exit cleanup critical.

## Test/Build Signals
Tests should cover create/find/remove, attach/detach counts, fork inheritance, remove-while-attached behavior, size and permission failures, `IPC_INFO`/`SHM_INFO`/`SHM_STAT`, and process-exit cleanup.
