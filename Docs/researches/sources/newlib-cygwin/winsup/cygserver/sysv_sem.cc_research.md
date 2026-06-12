# Research: sources/newlib-cygwin/winsup/cygserver/sysv_sem.cc

## Purpose
`sysv_sem.cc` implements System V semaphores for cygserver from a heavily modified FreeBSD source base. It manages semaphore sets, semaphore operations, control commands, wait queues, and `SEM_UNDO` adjustments applied when client processes exit.

## Important APIs/Data Structures
Public entry points are `seminit`, `semunload`, `semctl`/`__semctl`, `semget`, `semop`, and `semexit_myhook`. Important data structures include `struct sem`, `struct sem_undo`, `struct undo`, global `seminfo`, `sema`, per-set `sema_mtx`, semaphore pool `sem`, undo pool `semu`, undo list `semu_list`, and global `sem_mtx`.

## Control Flow
`seminit` fetches tunables, computes undo structure size, allocates pools, initializes per-set mutexes, clears descriptors, and initializes the undo list. `semget` finds or creates a set under `Giant`, checks permissions and limits, assigns a sequence number, and reserves a slice of the semaphore pool. `__semctl` handles metadata commands, get/set value commands, array commands, removal, and Cygwin info commands. `semop` copies the operation vector, validates permissions and indexes, repeatedly attempts the vector atomically, rolls back partial changes before sleeping, tracks waiter counts, handles `SEM_UNDO`, updates `sempid` and times, and wakes waiters. `semexit_myhook` finds a process undo vector and applies pending adjustments on process exit.

## Dependencies
The file depends on `woutsup.h`, `cygserver.h`, `process.h`, `cygserver_ipc.h`, BSD queue/macros, `copyin`, `copyout`, `ipcperm`, `msleep`, `wakeup`, and Cygwin process IDs carried in `struct proc`.

## Integration Points
`sem.cc` adapts wire requests to these functions. `process_cache` and IPC cleanup hooks ensure `semexit_myhook` runs for processes that created undo state. `bsd_mutex.cc` provides the `Giant`, per-set locks, and wait/wakeup behavior.

## Risks
Semaphore pool compaction on `IPC_RMID` shifts `sem_base` pointers for other sets and must remain globally locked. Undo bookkeeping is complex and must roll back correctly if space runs out. Several paths unlock for copyin/copyout or sleep and then revalidate state, making sequence validation and waiter counters essential.

## Test/Build Signals
Important runtime tests include set creation limits, `GETVAL`/`SETVAL`/`GETALL`/`SETALL`, blocking zero/decrement operations, `IPC_NOWAIT`, signal interruption, removal while blocked, and `SEM_UNDO` on process exit.
