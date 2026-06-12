# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/cygserver_msg.h

## Purpose

`cygserver_msg.h` declares the cygserver request wrapper for SysV message queue operations. It serializes `msgctl`, `msgget`, `msgrcv`, and `msgsnd` arguments, process IPC identity, and return values through the common `client_request` protocol.

## Important APIs and Data Structures

- `client_request_msg::msgop_t` selects `MSGOP_msgctl`, `MSGOP_msgget`, `MSGOP_msgrcv`, or `MSGOP_msgsnd`.
- The input parameter union combines a `proc ipcblk` with one of `msgctl_args`, `msgget_args`, `msgrcv_args`, or `msgsnd_args`.
- The output union returns either an `int ret` or `ssize_t rcv`.
- Client-side constructors correspond one-to-one to the four public message queue operations.
- Server-side declarations include `msginit()`, `msgunload()`, `msgctl()`, `msgget()`, `msgsnd()`, and `msgrcv()`.

## Control Flow

Client syscall wrappers construct `client_request_msg` with the operation arguments and current IPC process block, send it via `make_request()`, and read `retval()` or `rcvval()`. On the cygserver side, `serve()` dispatches by `msgop_t` to the matching SysV message queue implementation and writes the return union before replying.

## Dependencies

The header depends on `<sys/sysproto.h>` argument structs, `<cygwin/msg.h>`, `cygserver.h`, `cygserver_ipc.h`, and server-side transport/process-cache types.

## Integration Points

It integrates Cygwin's message queue syscalls with cygserver's shared IPC state. The common `proc` block supplies credentials and signal event information for permission checks and interruptible waits.

## Risks

The request carries raw user pointers in syscall argument structs, so client/server code must marshal or access data carefully according to process context. `retval()` returns `-1` when `msglen()` is zero, making message length validation part of error handling. Blocking receive/send paths depend on correct signal-event propagation from `cygserver_ipc.h`.

## Test and Build Signals

Build signals include availability of message queue syscall argument types and successful client/server conditional compilation. Runtime signals include passing SysV message queue tests for create, control, send, receive, permission errors, blocking interruption, and cleanup through `msgunload()`.
