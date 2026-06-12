# Research: sources/newlib-cygwin/winsup/cygwin/msg.cc

## Purpose

`msg.cc` implements Cygwin's exported XSI System V message queue APIs by packaging requests for `cygserver`. It does not implement message queues locally; it validates syscall-level inputs enough to select operations, then delegates `msgctl`, `msgget`, `msgrcv`, and `msgsnd` to server-side IPC handling.

## Important APIs and Data Structures

- `client_request_msg` constructors build request payloads for `MSGOP_msgctl`, `MSGOP_msgget`, `MSGOP_msgrcv`, and `MSGOP_msgsnd`.
- Exported APIs: `msgctl`, `msgget`, `msgrcv`, and `msgsnd`.
- Request payload fields are populated through `_parameters.in.*` structures from `cygserver_msg.h`.
- `ipc_set_proc_info` embeds process IPC identity into each request.

## Control Flow

Each public function logs its arguments with `syscall_printf`, constructs a `client_request_msg`, calls `make_request`, checks the returned syscall-specific result, and maps server error codes to `errno`. Pointer-touching functions are wrapped in Cygwin's structured exception macros so bad user pointers produce failure rather than process crashes.

`msgctl` additionally validates `cmd` against accepted commands: `IPC_STAT`, `IPC_SET`, `IPC_RMID`, `IPC_INFO`, and `MSG_INFO`. Unsupported commands set `EINVAL` without contacting the server.

## Dependencies

The file depends on `winsup.h`, `<unistd.h>`, `sigproc.h`, `cygtls.h`, and `cygserver_msg.h`. It relies on the generic `client_request` base class, server request type `CYGSERVER_REQUEST_MSG`, IPC process metadata helpers, and Cygwin exception/errno infrastructure.

## Integration Points

- The implementation requires a functioning cygserver message-queue backend.
- Request structures must match the server-side `cygserver_msg` protocol exactly.
- `msgrcv` returns `request.rcvval()` while the other APIs use `request.retval()`, so server result encoding differs by operation.
- User pointers for message buffers and `msqid_ds` are passed through the request contract for server-side processing.

## Risks

- Any mismatch between client request layout and cygserver expectations can corrupt IPC operations or return wrong errors.
- User-buffer validation is mostly deferred; bad pointers are caught only through exception handling around request construction and server interaction.
- `msgctl` accepts only listed commands, so adding new SysV message commands requires updating this switch.
- Server availability and permissions dominate runtime behavior; local tests without cygserver can fail even when this wrapper code is correct.

## Test and Build Signals

- Build signals include constructor signatures and `_parameters` layout matching `cygserver_msg.h`.
- Runtime tests should exercise create/open, send, receive, remove, permission failures, invalid commands, bad queue ids, nonblocking flags, and bad user pointers with cygserver running.
