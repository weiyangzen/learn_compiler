# Research: sources/newlib-cygwin/winsup/cygserver/sysv_msg.cc

## Purpose
`sysv_msg.cc` implements System V message queues inside cygserver using a heavily modified FreeBSD kernel source base. It provides queue allocation, message send/receive, control operations, blocking waits, and Cygwin-specific information queries.

## Important APIs/Data Structures
Public entry points are `msginit`, `msgunload`, `msgctl`, `msgget`, `msgsnd`, and `msgrcv`. Core data structures include `struct msg`, `struct msgmap`, global `msginfo`, `msgpool`, `msgmaps`, `msghdrs`, `msqids`, `free_msghdrs`, `free_msgmaps`, and mutex `msq_mtx`. Cygwin builds also maintain `msg_info`.

## Control Flow
`msginit` reads tunables, validates segment size and count, allocates the global pools, chains free segment and message-header lists, initializes queue descriptors, and initializes `msq_mtx`. `msgget` finds or creates a queue by key, validates permissions, and returns a sequence-bearing IPC ID. `msgsnd` checks permissions and resource availability, optionally sleeps until space/header/segment resources are available, locks the queue while copying from the client, appends the message, updates stats, and wakes waiters. `msgrcv` searches for a matching message by type rules, optionally sleeps, removes a message, copies type and body out, frees segments, and wakes senders. `msgctl` handles `IPC_RMID`, `IPC_SET`, `IPC_STAT`, and Cygwin `IPC_INFO`/`MSG_INFO`.

## Dependencies
The file depends on `woutsup.h`, `cygserver.h`, `process.h`, `cygserver_ipc.h`, BSD IPC headers, `copyin`, `copyout`, `ipcperm`, `suser`, `msleep`, `wakeup`, and tunable/logging helpers.

## Integration Points
`msg.cc` dispatches client requests into these entry points with a synthetic BSD `thread`. `bsd_mutex.cc` provides the locking/sleep semantics, and cygserver shutdown calls `msgunload` through IPC unload coordination.

## Risks
The implementation relies on global fixed-size pools, so tunable validation is critical. Copyin/copyout deliberately drop and reacquire `msq_mtx`, making the `MSG_LOCKED` flag important for preventing queue reuse during user-buffer access. Sequence-number validation protects stale IDs but must remain consistent with `IPCID` macros.

## Test/Build Signals
Test coverage should include queue create/remove, permission failures, `IPC_NOWAIT`, blocking send/receive wakeups, signal interruption, type-selection behavior, oversized messages, and Cygwin `IPC_INFO`/`MSG_INFO` commands.
