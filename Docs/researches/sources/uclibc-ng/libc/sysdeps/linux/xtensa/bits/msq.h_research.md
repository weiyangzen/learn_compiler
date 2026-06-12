# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/bits/msq.h

## Purpose

Defines Xtensa/Linux System V message queue structures and constants.

## Important APIs/Data Structures

Provides `MSG_NOERROR`, GNU message commands, `struct msqid_ds`, `struct msginfo`, and compatibility alias `msg_cbytes`.

## Control Flow

No runtime flow exists; wrappers and applications use these layouts when calling message queue syscalls.

## Dependencies

Depends on `<bits/types.h>`, `struct ipc_perm`, and Linux message queue ABI layout.

## Integration Points

Integrated with `<sys/msg.h>` and uClibc SysV IPC wrappers.

## Risks

Field order and padding are ABI-sensitive, especially timestamps and byte counters.

## Test/Build Signals

Signals are message queue runtime tests for `msgget`, `msgsnd`, `msgrcv`, and `msgctl IPC_STAT`.
