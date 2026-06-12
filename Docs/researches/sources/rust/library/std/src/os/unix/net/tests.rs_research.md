# Research: sources/rust/library/std/src/os/unix/net/tests.rs

## Purpose
Exercises Unix-domain networking behavior across streams, listeners, datagrams, abstract addresses, peeking, timeouts, and ancillary data.

## Important APIs/Data Structures
Tests use `UnixStream`, `UnixListener`, `UnixDatagram`, `SocketAddr`, platform `SocketAddrExt`/`UnixSocketExt`, `SocketAncillary`, `AncillaryData`, `SocketCred`, `IoSlice`, `IoSliceMut`, and temporary directories.

## Control Flow
Tests create filesystem or abstract socket addresses, spawn helper threads for stream peers, exchange bytes, assert address classifications, and validate error kinds. Ancillary tests build control buffers, send fds or credentials, receive messages, iterate ancillary messages, and close received raw fds.

## Dependencies
Depends on the sibling `net` module, `crate::io`, target-specific platform net extension traits, Unix raw fd access on selected targets, `tmpdir`, threads, durations, and libc for closing received fds or reading process identity.

## Integration Points
Compiled as `std::os::unix::net` tests. It validates cross-file integration among address handling, stream/listener/datagram wrappers, ancillary helpers, and platform extension traits.

## Risks
Many tests are target-gated or ignored due to Android SELinux, Cygwin behavior, VxWorks missing Unix sockets, and Cygwin abstract-socket/recvmsg limitations. The suite encodes platform behavior expectations, so changing cfgs can either expose unsupported tests or miss regressions.

## Test/Build Signals
Passing tests signal working core Unix socket behavior, timeout error mapping, abstract namespace support, peeking semantics, and ancillary fd/credential passing. Skipped tests are also meaningful platform support documentation.
