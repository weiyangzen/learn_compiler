# Research: sources/newlib-cygwin/winsup/cygserver/transport_pipes.cc

## Purpose
`transport_pipes.cc` implements cygserver's IPC transport over Windows named pipes. It supports server listen/accept, client connect with retry behavior, synchronous byte reads/writes, endpoint close semantics, and server-side client impersonation.

## Important APIs/Data Structures
The key class is `transport_layer_pipes`. It stores `_pipe_name`, `_hPipe`, `_is_accepted_endpoint`, and `_is_listening_endpoint`. Static server handles `listen_pipe` and `connect_pipe` hold the initial pipe instance and a client-side instance used to avoid a creation race. Constants control pipe connect retry count and wait timeout.

## Control Flow
Construction builds a pipe name from `\\.\pipe\cygwin-`, the Cygwin instance key from `CW_GET_INSTKEY`, and `-lpc`. Server `listen` creates the first pipe instance with `FILE_FLAG_FIRST_PIPE_INSTANCE` and opens a matching client instance to avoid races. `accept` creates a new pipe instance, calls `ConnectNamedPipe`, and returns an accepted endpoint. `connect` repeatedly calls `CreateFileW`, using `WaitNamedPipeW` and an `assume_cygserver` flag to retry harder after a known-good connection. `read` and `write` call `ReadFile`/`WriteFile`. `close` flushes, disconnects, and closes accepted endpoints; inside-Cygwin client handles are protected/force-closed.

## Dependencies
The file depends on Win32 named-pipe APIs, `cygwin_internal`, security attributes `sec_all_nih`, `transport.h`, `transport_pipes.h`, and conditional inside-DLL handle protection from `security.h`.

## Integration Points
`transport.cc` returns this transport for all cygserver connections. Server-side request handling depends on `ImpersonateNamedPipeClient` and `RevertToSelf` here for identity-sensitive requests.

## Risks
Error mapping for read/write currently collapses failures to `EINVAL`. The server accept loop treats create/connect failures as recoverable without detailed classification. `FlushFileBuffers` on close can block until clients read pending data.

## Test/Build Signals
Runtime signals include daemon startup with exclusive pipe creation, client connection retries under load, request/reply byte transport, impersonation success, and clean disconnects.
