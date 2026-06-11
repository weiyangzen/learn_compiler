# Research: sources/systemtap/testsuite/systemtap.syscall/msg_queue.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/msg_queue.c`
System V message queue coverage using `msgget`, `msgsnd`, `msgrcv`, and `msgctl`. It creates a private queue, sends/receives a `struct msg_buf`, removes the queue, then explores invalid ids, pointers, sizes, types, flags, and control commands. Integration role is SysV IPC syscall decoding, including optional `IPC_64` pretty-print behavior.
