# Research: sources/perfetto/src/base/unix_socket_unittest.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/base/unix_socket_unittest.cc`
- Purpose: broad behavioral and regression suite for `base::UnixSocket`/`UnixSocketRaw`; exercises connection lifecycle, data transfer, FD passing, shared memory, sockaddr formatting, timeouts, peer credentials, CLOEXEC, vsock, and filesystem/abstract Unix socket handling.
- Important symbols/config: `MockEventListener` adapts `OnNewIncomingConnection(std::unique_ptr<UnixSocket>)` into gMock-friendly raw-pointer expectations; `UnixSocketTest` uses `TestTaskRunner`; `SKIP_IF_VSOCK_LOOPBACK_NOT_SUPPORTED()` gates Linux/Android vsock tests.
- Dependencies/integration: depends on `perfetto/ext/base/unix_socket.h`, `TestTaskRunner`, `ipc::TestSocket`, `Pipe`, `PeriodicTask`, temp file/dir helpers, and OS syscalls (`fork`, `mmap`, `sigaction`, `connect`, `fcntl`, `setsockopt`).
- Risks/study notes: tests encode many cross-platform quirks explicitly, e.g. Windows delayed disconnect detection, spurious EOF `OnDataAvailable`, macOS timeout `EINVAL`, Linux-only peer PID/vsock/abstract socket semantics. This file is effectively a compatibility spec for socket-layer edge cases.
