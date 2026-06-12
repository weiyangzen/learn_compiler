# Research: sources/newlib-cygwin/winsup/cygwin/sem.cc

## Purpose
This file implements the Cygwin DLL side of XSI System V semaphore operations by packaging calls into cygserver requests. It does not implement semaphore storage locally; it marshals `semctl`, `semget`, and `semop` parameters into `client_request_sem` messages.

## Important APIs/data structures
- Exported APIs: `semctl`, `semget`, and `semop`.
- `client_request_sem` constructors represent three operations: `SEMOP_semctl`, `SEMOP_semget`, and `SEMOP_semop`.
- The request parameter block includes IPC process identity via `ipc_set_proc_info`, operation-specific args, and a message length set to the input parameter size.
- `union semun` is consumed for `semctl` commands that need an extra argument.

## Control flow
Each public API logs the call through `syscall_printf`, constructs a `client_request_sem`, calls `make_request`, checks both transport failure and server return value, maps the server error through `set_errno`, and returns either the server result or `-1`.

`semctl` conditionally reads the variadic `union semun` argument for commands that require it, then protects the request in a structured exception block so bad user pointers become `EFAULT`. `semop` uses the same exception pattern for the `sembuf` array pointer. `semget` is non-variadic and does not need local pointer probing beyond the cygserver request path.

## Dependencies
The file depends on `cygserver_sem.h` for request structures and operation IDs, `sigproc.h` for IPC process metadata helpers, `cygtls.h`, `winsup.h`, and normal errno/logging support.

## Integration points
The actual semaphore behavior is implemented by cygserver. This DLL layer must match the request ABI expected by the cygserver semaphore service. It also integrates with Cygwin tracing through `syscall_printf` and with process credential tracking through `ipc_set_proc_info`.

## Risks
The pointer fields passed to cygserver (`union semun`, `sembuf *`) require server/client agreement about address-space access and validation. Variadic `semctl` must keep its command list aligned with commands that really require an argument. Any request-structure change must be synchronized with the server side.

## Test/build signals
Build validation should confirm that `cygserver_sem.h` and `union semun` definitions match the exported functions. Runtime signals include System V semaphore tests for create/open, `IPC_STAT`, `IPC_SET`, `GETALL`, `SETALL`, `SETVAL`, blocking and nonblocking `semop`, invalid IDs, invalid pointers, and cygserver unavailable/error propagation.
