# Research: sources/rust/library/std/src/os/unix/net/ancillary.rs

## Purpose
Implements unstable Unix socket ancillary data support for vectored send/receive, file descriptor passing, and credential passing on selected platforms.

## Important APIs/Data Structures
Important public types are `SocketAncillary<'a>`, `Messages<'a>`, `AncillaryData<'a>`, `AncillaryError`, `ScmRights<'a>`, `ScmCredentials<'a>`, and `SocketCred`. Private helpers include `recv_vectored_with_ancillary_from`, `send_vectored_with_ancillary_to`, `add_to_ancillary_data`, and `AncillaryDataIter`.

## Control Flow
Receive builds an `msghdr`, points it at IO slices and the ancillary buffer, calls `Socket::recv_msg`, records used control length and truncation flags, and parses the sender address. Send builds an `msghdr` from optional path, IO slices, and used ancillary length before calling `Socket::send_msg`. Adding data computes `CMSG_SPACE`, checks capacity/overflow, zeroes new buffer space, walks to the last control message, writes header fields, and copies payload bytes. Iteration uses `CMSG_FIRSTHDR`/`CMSG_NXTHDR` and guards against OSes that return the same pointer for zero-length headers.

## Dependencies
Depends on `libc` CMSG macros/types, `Socket`, `SocketAddr`, `sockaddr_un`, `IoSlice`, `IoSliceMut`, raw fd types, `Path`, and unsafe pointer/slice operations.

## Integration Points
Called from `UnixStream` and `UnixDatagram` ancillary methods. Public ancillary types are re-exported by `std::os::unix::net` on Android/Linux/Cygwin doc/build cfgs.

## Risks
This is unsafe and ABI-heavy. Incorrect control-message length math can cause truncated data, unknown-message parsing, or memory unsafety. FreeBSD and NetBSD credential layouts differ from Linux/Cygwin. Received file descriptors are raw and must be closed or owned by callers.

## Test/Build Signals
`unix/net/tests.rs` covers fd passing on streams/datagrams and credential passing on Linux/Android/Cygwin cfgs, with some target ignores. Passing tests signal CMSG layout and send/recv integration are working.
