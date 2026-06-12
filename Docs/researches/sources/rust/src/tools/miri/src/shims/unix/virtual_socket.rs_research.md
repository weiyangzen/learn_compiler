# Research: sources/rust/src/tools/miri/src/shims/unix/virtual_socket.rs

## Purpose

This file implements Miri-internal virtual sockets that are not backed by host file descriptors. It supports `socketpair` and `pipe` using in-memory buffers, scheduler blocking, vector-clock synchronization, fd flags, and epoll readiness.

## Important APIs and Data Structures

- `MAX_SOCKETPAIR_BUFFER_CAPACITY` caps each in-memory buffer.
- `VirtualSocketType` distinguishes bidirectional socketpair fds from pipe read and write ends.
- `VirtualSocket` stores an optional read buffer, weak peer fd, lost-data flag, blocked reader/writer thread lists, nonblocking flag, and fd type.
- `Buffer` stores queued bytes plus a `VClock` used to synchronize reads with prior writes.
- `FileDescription for VirtualSocket` implements metadata, destruction notifications, read/write delegation, and `O_NONBLOCK` flag handling.
- `UnixFileDescription for VirtualSocket` computes epoll readiness.
- Public `socketpair` and `pipe2` create paired fds and write them into target memory.

## Control Flow

`socketpair` validates `AF_UNIX`/`AF_LOCAL`, `SOCK_STREAM`, allowed Linux/Android flags, and protocol zero, then creates two `VirtualSocket` descriptions with their own read buffers and weak peer references. `pipe2` validates `O_NONBLOCK`/`O_CLOEXEC`, creates a read end with a buffer and a write end without one, links them, inserts fds, and writes the fd pair.

Writes target the peer's read buffer. If the peer is gone, writes return broken pipe; if writing to a pipe read end, they return `EBADF`; if the buffer is full, nonblocking writes return `WouldBlock` and blocking writes park the thread for virtual socket readiness. Successful writes release the current clock into the buffer, copy bytes, unblock peer readers, and update epoll events. Reads from empty buffers return EOF when the peer is gone, `WouldBlock` for nonblocking reads, or block. Successful reads acquire the buffer clock, copy bytes out, unblock peer writers, and update readiness.

## Dependencies

The file depends on Miri fd-table types, weak/strong file description references, scheduler block/unblock APIs, vector clocks, host read/write bridge helpers for byte copying, Unix fd flag constants, target OS detection for socketpair flags, epoll readiness updates, and metadata mode names.

## Integration Points

Shared Unix and target-specific foreign item routers call `socketpair` and `pipe2`. Generic fd read/write/close/fcntl paths operate through the `FileDescription` implementation. Epoll support uses `UnixFileDescription::epoll_active_events` to expose readiness for pipes and socketpairs without registering host sources.

## Risks

The buffer capacity is arbitrary and may not match a host kernel. Epoll writable notifications are approximate, especially because real Linux has thresholds before marking pipes writable. Blocking queues unblock all waiting threads in fixed order, with a FIXME about randomization. Reading from the pipe write end is still an unsupported diagnostic rather than a clean `EBADF` because of error-kind limitations. Lost data on close is modeled as `EPOLLERR` on the peer but only through the file's custom flag.

## Test and Build Signals

Build signals are successful Unix Miri compilation with fd and epoll traits. Runtime signals include `socketpair` and `pipe` read/write tests, blocking and nonblocking `WouldBlock` behavior, EOF after peer close, broken-pipe writes after read-end close, `fcntl` `O_NONBLOCK` toggling, metadata mode checks, epoll `IN`/`OUT`/`HUP`/`RDHUP`/`ERR` readiness tests, and data-race synchronization through vector-clock acquire/release.
