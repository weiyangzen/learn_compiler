# Research: sources/rust/library/std/src/sys/net/connection/uefi/tcp4.rs

## Purpose
Implements the concrete UEFI TCP4 protocol wrapper used by `std::net` on UEFI targets.

## Important APIs/Data Structures
`Tcp4` stores a child handle, a non-null `tcp4::Protocol` pointer, an `AtomicBool` completion flag, and the service binding protocol used to destroy children. Constants set type of service and TTL defaults. Methods include `new`, `configure`, `get_mode_data`, `accept`, `connect`, `write`, `write_vectored`, `read`, `read_vectored`, `wait_or_cancel`, `cancel`, `poll`, and `Drop`.

## Control Flow
`new` opens the TCP4 service binding and protocol. `configure` builds `tcp4::ConfigData` from Rust IPv4 socket addresses. Asynchronous operations create a UEFI event whose callback toggles the atomic flag, issue the protocol operation, poll until completion or timeout, then inspect the completion token status. Vectored IO builds variable-sized UEFI packet structures with fragment tables.

## Dependencies
Depends on `r_efi` TCP4 protocol types, UEFI helper functions and `UefiBox`, `SocketAddrV4`, `AtomicBool`, `Instant`, and raw pointer manipulation.

## Integration Points
Called by `tcp.rs` and indirectly by UEFI `TcpStream`/`TcpListener`. It is also responsible for returning `ConfigData` used to derive Rust socket addresses and option values.

## Risks
Most operations are unsafe FFI token lifetimes and pointer layout work. Event completion uses relaxed atomic ordering and active polling. Vectored IO assumes `IoSlice`/`IoSliceMut` layout matches `tcp4::FragmentData`. Timeout cancellation ignores cancel errors after a timed-out wait. Drop must use the correct service binding for both created and accepted child handles.

## Test/Build Signals
Build catches protocol signature and struct layout mismatches. Runtime signals require firmware TCP4 operations for connect, accept, transmit, receive, timeout cancellation, and child destruction.
