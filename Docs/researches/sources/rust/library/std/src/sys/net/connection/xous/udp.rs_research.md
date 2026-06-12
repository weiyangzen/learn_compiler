# Research: sources/rust/library/std/src/sys/net/connection/xous/udp.rs

## Purpose
Implements Xous `UdpSocket` over net server IPC, including local binding, connected peer emulation, send/receive, timeouts, TTL, and close behavior.

## Important APIs/Data Structures
`UdpSocket` stores fd, local address, optional remote address in `Cell`, read/write timeout cells in milliseconds, clone count, and nonblocking state. It uses shared `ConnectRequest`, `SendData`, `ReceiveData`, and `NetError` structures.

## Control Flow
`bind` serializes the local address into a `StdUdpBind` request. `recv_inner` lends a receive buffer, encoding blocking/nonblocking and timeout state, then decodes peer address and payload. `send_to` serializes destination, payload length, and data, then retries `try_lend_mut` until the write timeout expires or the server accepts the request. `connect` only records the default peer locally. Drop closes the fd on last clone.

## Dependencies
Depends on Xous IPC functions, service enums, default address types, `Cell`, `Arc<AtomicUsize>`, and `Duration`.

## Integration Points
Re-exported by the Xous networking module as `UdpSocket`. It must match the Xous net server wire format and is used by the public UDP APIs in `std::net`.

## Risks
Payload length is encoded as `u16` but copied into a 4096-byte buffer; large buffers are truncated by available IPC storage while the encoded length uses the original `buf.len() as u16`. Broadcast and multicast are unsupported. Drop unwraps close errors. Timeout behavior for sends is client-side retry logic and may busy-yield under server queue pressure.

## Test/Build Signals
Runtime signals should cover bind, send_to, connected send, recv/peek, nonblocking would-block, timeout behavior, TTL set/get, clone/drop close behavior, and unsupported multicast/broadcast methods.
