# Research: sources/uclibc-ng/libc/misc/sysvipc/msgq.c

## Purpose

`msgq.c is the shared implementation for System V message queue APIs selected by L_msgctl`, `L_msgget`, `L_msgrcv`, `and L_msgsnd` wrappers.

## Important APIs and Data Structures

Important APIs are `msgctl`, `msgget`, `msgrcv`, `and msgsnd. Data structures include struct msqid_ds`, `struct msgbuf`, `fallback struct new_msg_buf for multiplexed msgrcv`, `and a time64 helper union used to reinterpret struct msqid_ds *` as a generic pointer.

## Control Flow

`msgctl` uses direct `__NR_msgctl` when available, ORs commands with `__IPC_64`, and patches split time fields into full `__time_t` on selected 32-bit time64 architectures. Otherwise it calls `__syscall_ipc(IPCOP_msgctl, ...)`. `msgget` similarly uses direct or multiplexed syscalls. `msgrcv` and `msgsnd` wrap direct or multiplexed syscall helpers and switch to asynchronous cancellation around the blocking call when native threads are enabled.

## Dependencies

It depends on `<sys/msg.h>`, `<errno.h>`, `ipc.h`, `syscall-generation macros`, `and optional sysdep-cancel.h` for thread cancellation.

## Integration Points

Wrapper files include this implementation to create separate message queue symbols. It integrates with kernel direct syscall ABIs and the legacy `ipc` multiplexer fallback.

## Risks

Risk centers on ABI packing: the fallback `msgrcv argument bundle`, `__IPC_64` flagging, and time64 field reconstruction must match architecture kernel layouts. Cancellation wrappers must preserve correct behavior for blocking message operations.

## Test/Build Signals

Build signals are successful objects for all four wrappers under direct-syscall and multiplexer configurations. Tests should cover queue creation, send/receive, `IPC_STAT`, `IPC_RMID`, blocking cancellation, and time fields on 32-bit time64 targets.
