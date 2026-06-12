# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/socket_unix.cc

## Purpose

`socket_unix.cc` implements the newer AF_UNIX handler under `__WITH_AF_UNIX`, representing Unix-domain sockets with NT named pipes plus either NT namespace symbolic links for abstract names or Cygwin-specific reparse points for pathname sockets. It manages bind/listen/connect/accept state, pipe creation and waiting, credential exchange, socket names, shutdown propagation, and filesystem metadata behavior for socket pathnames.

## Important APIs/Data Structures

- `GUID __cygwin_socket_guid` and `IO_REPARSE_TAG_CYGUNIX` identify Cygwin socket reparse points.
- `sun_name_t` stores bounded `sockaddr_un` names and guarantees an extra NUL byte for internal use.
- `af_unix_pkt_hdr_t` describes message packets carried over pipes: total length, admin flag, shutdown bits, socket-name length, ancillary-data length, and user-data length.
- `af_unix_shmem_t` is mapped through `create_shmem()`/`reopen_shmem()` and stores credentials and shared socket state used across dup/fork/exec.
- Pipe helpers include `gen_pipe_name()`, `create_pipe()`, `create_pipe_instance()`, `open_pipe()`, `wait_pipe()`, `wait_pipe_thread()`, `listen_pipe()`, `peek_pipe()`, and `disconnect_pipe()`.

## Control Flow

`socket()` validates stream/datagram type, creates shared memory, initializes AF_UNIX type, buffer sizes, flags, credentials, and a unique inode without immediately creating a pipe. `bind()` serializes binding, generates the named-pipe basename, creates a pipe immediately for datagram sockets, and creates either an abstract NT symlink or a filesystem reparse point that stores the pipe name. Unnamed binds autobind to a Linux-compatible abstract 5-hex-digit name.

For stream sockets, `listen()` requires a prior bind, creates a multi-instance named pipe, sets local credentials, and enters listener state. `connect()` validates the peer name, resolves the symlink or reparse point to a pipe name, checks the encoded socket type, and opens or waits for a pipe instance. Blocking connects wait up to the Linux-like 20-second default; nonblocking connects leave a waiter thread running and report `EINPROGRESS`. `accept4()` waits for a pipe connection, swaps in a fresh listening instance, builds a new handler for the accepted pipe handle, sends local socket info, receives peer info, fills the optional peer address, and publishes a new fd.

Administrative packets communicate socket names, credentials, and shutdown state. `send_sock_info()` writes local name and optional `SCM_CREDENTIALS`; `recv_peer_info()` reads the corresponding packet after connect/accept; `grab_admin_pkg()` peeks and consumes later administrative packets before normal data handling. `shutdown()` records local shutdown bits and sends an admin packet to the peer. Filesystem operations on socket files delegate to disk-file handlers when `dev().isfs()` or `O_PATH` is involved.

## Dependencies

The implementation depends heavily on NT native APIs: sections and mapped views, named-pipe FS controls, reparse-point FS controls, symbolic-link objects, object attributes, and status-code translation. It also uses Cygwin path conversion, transaction helpers, fd allocation, shared installation keys, signal/cancellation waits, socket base state/locks, `struct ucred`, and Cygwin ACL/security helpers.

## Integration Points

The handler integrates with Cygwin's socket syscall layer for AF_UNIX create/bind/listen/connect/accept/shutdown, with fd duplication and fork/exec handle fixups, with pathname filesystem operations on socket nodes, with `SO_PASSCRED`, `SO_PEERCRED`, `SO_ERROR`, `SO_REUSEADDR`, buffer and timeout options, and with `fcntl`/`ioctl` nonblocking transitions that update pipe completion mode.

## Risks

This file has many concurrency-sensitive state transitions: bind state, connect state, pipe instance replacement, waiter-thread teardown, shared-memory remapping, and admin-packet consumption. Nonblocking connect depends on a background thread, a termination event, and later `SO_ERROR` observation. Abstract sockets are represented by NT symlinks whose lifetime follows open handles, while pathname sockets rely on reparse point support and optional filesystem transactions. Packet framing is capped around pipe/message limits and must stay consistent with ancillary data handling. In the visible code, normal `recvmsg()` and `sendmsg()` bodies currently return `EAFNOSUPPORT`, so AF_UNIX data-plane completeness depends on code outside this file version or future implementation.

## Test/Build Signals

Build signals include compiling both with and without `__WITH_AF_UNIX`, NT reparse/pipe headers, and correct GUID/tag definitions. Runtime coverage should include abstract and pathname bind/connect, autobind, stream listen/accept with multiple clients, datagram bind behavior, nonblocking connect and later `SO_ERROR`, timeout and interrupted connect waits, shutdown propagation, credential exchange through `SO_PEERCRED`, `SO_PASSCRED` autobind behavior, `O_PATH` and metadata operations on socket files, fork/exec/dup remapping of shared memory and handles, and cleanup of waiter threads and pipe handles on close.
