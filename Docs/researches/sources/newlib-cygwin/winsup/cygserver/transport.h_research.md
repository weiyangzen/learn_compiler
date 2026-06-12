# Research: sources/newlib-cygwin/winsup/cygserver/transport.h

## Purpose
`transport.h` declares the abstract IPC transport interface used by cygserver clients and the daemon. It decouples request serialization from the concrete named-pipe implementation.

## Important APIs/Data Structures
The central type is `transport_layer_base`, with virtual methods `listen`, `accept`, `close`, `read`, `write`, `connect`, `impersonate_client`, and `revert_to_self` depending on build mode. The header also declares `create_server_transport`.

## Control Flow
Server-side code listens and accepts connection endpoints, then reads/writes request frames. Client-side code connects and reads/writes frames. Outside-DLL server builds can impersonate and revert client identity through the accepted endpoint.

## Dependencies
The header assumes `ssize_t` and `size_t` are available from included system headers in the consuming translation unit. Concrete implementation is provided by `transport_pipes.h`/`.cc`.

## Integration Points
`client.cc`, `cygserver.cc`, `msg.cc`, `sem.cc`, `shm.cc`, `setpwd.cc`, and TTY attach code all depend on this interface.

## Risks
The interface is synchronous and byte-stream oriented; callers must enforce complete header/body reads and writes. Server-only methods are compiled out under `__INSIDE_CYGWIN__`, so code sharing must respect conditional availability.

## Test/Build Signals
Compilation in both server and DLL contexts validates conditional declarations. Runtime tests are successful request/reply exchanges and server-side impersonation paths.
