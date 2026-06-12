# Research: sources/newlib-cygwin/winsup/cygserver/msg.cc

## Purpose
`msg.cc` is the cygserver request adapter for System V message queue operations. It validates a serialized Cygwin request, impersonates the client long enough to refresh identity information, then dispatches to the BSD-derived message queue implementation in `sysv_msg.cc`.

## Important APIs/Data Structures
The file defines `client_request_msg::client_request_msg` and `client_request_msg::serve`. Request and response data live in `_parameters`, whose input carries `ipcblk`, `msgop`, and operation-specific argument structs; output carries either `ret` or `rcv`.

## Control Flow
`serve` rejects unexpected body lengths. If message queues are disabled, it returns `ENOSYS` and an operation-appropriate failure result. Otherwise it retrieves or creates a `process` from the `process_cache`, impersonates the pipe client, runs `adjust_identity_info`, reverts immediately, releases the process cache lock, builds a `thread td`, and switches on `MSGOP_msgctl`, `MSGOP_msgget`, `MSGOP_msgrcv`, or `MSGOP_msgsnd`. It frees any allocated group list, stores the syscall error in the request header, places the BSD return value in output, and sends a fixed-size reply body.

## Dependencies
Dependencies include `woutsup.h`, `cygserver.h`, `process.h`, `transport.h`, `cygserver_ipc.h`, and `cygserver_msg.h`. It calls `msgctl`, `msgget`, `msgrcv`, and `msgsnd` from `sysv_msg.cc`.

## Integration Points
This adapter is selected by `client_request::handle_request` for `CYGSERVER_REQUEST_MSG`. It links client identity and process lifetime tracking to the imported IPC implementation.

## Risks
Correctness depends on the input layout matching `cygserver_msg.h`. The process is released before the `thread` object is used because the System V code manages its own synchronization; this is a deliberate but subtle lifetime contract. Failure to free `gidlist` would leak per-request identity data.

## Test/Build Signals
Test signals include `msgget`, `msgsnd`, `msgrcv`, and `msgctl` through the Cygwin DLL with cygserver enabled, plus disabled-message-queue configuration returning `ENOSYS`.
