# Research: sources/rust/library/std/src/sys/net/connection/xous/tcpstream.rs

## Purpose
Implements Xous `TcpStream` over the net server IPC protocol.

## Important APIs/Data Structures
`TcpStream` stores fd, local and remote ports, peer address, atomic read/write timeout values in milliseconds, clone count, and nonblocking state. `ReadOrPeek` distinguishes receive operations. `sockaddr_to_buf` serializes connection requests.

## Control Flow
`connect` resolves addresses through `each_addr` and calls `connect_timeout`, which serializes address and duration into a `ConnectRequest` and decodes fd and ports from the response. Reads and peeks lend a `ReceiveData` buffer to `StdTcpRx` or `StdTcpPeek`; writes copy up to 4096 bytes into `SendData` and call `StdTcpTx`. Address and socket option methods use scalar or lend IPC. Drop closes the fd on the last clone.

## Dependencies
Depends on Xous service calls, shared IPC buffers and `NetError`, `Duration`, atomics, default vectored IO helpers, and address conversion types.

## Integration Points
Created directly by connect or by `TcpListener::accept`. Re-exported as the Xous `TcpStream` implementation consumed by `std::net`.

## Risks
Reads and writes are capped by 4096-byte IPC buffers; callers may see short IO. Manual response offsets and error-code bytes must match the net server. Drop unwraps close errors. Linger and keepalive are unsupported. `remote_port` is stored separately from `peer_addr`, so mismatches are possible if construction data diverges.

## Test/Build Signals
Runtime signals include connect timeout, read/peek/write short-buffer behavior, would-block and timed-out errors, nodelay and TTL set/get, local address query, clone/drop close semantics, and shutdown.
