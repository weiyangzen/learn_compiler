# Research: sources/rust/src/tools/miri/tests/pass-dep/libc/libc-socket-no-blocking-epoll.rs

## Purpose
Tests non-blocking TCP socket behavior together with epoll readiness for connect, accept, recv, send, shutdown, peek, and short-read/write transitions.

## Important APIs/Data Structures
- Entry points and helpers: `main`, `test_connect_nonblock`, `test_accept_nonblock`, `test_connect_nonblock_err`, `test_recv_nonblock`, `test_send_nonblock`, `test_shutdown_read_write`, `test_shutdown_read`, `test_shutdown_write`, `test_readiness_after_short_read`, `test_readiness_after_short_peek`, `test_readiness_after_short_write`.
- Local data structures: no substantial custom types; the test primarily uses standard, libc, or crate-provided types.
- Constants/statics: `TEST_BYTES`.
- Important called APIs: `libc::AF_INET`, `libc::EPOLLERR`, `libc::F_SETFL`, `libc::MSG_PEEK`, `libc::O_NONBLOCK`, `libc::SHUT_RD`, `libc::SHUT_RDWR`, `libc::SHUT_WR`, `libc::SOCK_STREAM`, `libc::SOL_SOCKET`, `libc::SO_ERROR`, `libc::c_int`, `libc::epoll_create1`, `libc::fcntl`, `libc::getpeername`, `libc::read`, `libc::recv`, `libc::send`, `std/core::io::ErrorKind`, `std/core::thread`, `std/core::time::Duration`.

## Control Flow
`main` drives the scenario by invoking `test_connect_nonblock`, `test_accept_nonblock`, `test_connect_nonblock_err`, `test_recv_nonblock`, `test_send_nonblock`, `test_shutdown_read_write`, `test_shutdown_read`, `test_shutdown_write`, `test_readiness_after_short_read`, `test_readiness_after_short_peek`, `test_readiness_after_short_write`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result. It also creates additional threads or tasks, so synchronization/wakeup order is part of the tested behavior. Socket setup/teardown is local to the helpers, with loopback or paired endpoints used to keep the test self-contained.

## Dependencies
- Test directives: `//@only-target: linux android illumos`; `//@compile-flags: -Zmiri-disable-isolation`.
- Source dependencies include local modules `libc_utils`; imports `std::io::ErrorKind`, `std::thread`, `std::time::Duration`, `libc_utils::epoll::*`, `libc_utils::*`; external crates/APIs `libc::AF_INET, libc::EPOLLERR, libc::F_SETFL, libc::MSG_PEEK, libc::O_NONBLOCK, libc::SHUT_RD, libc::SHUT_RDWR, libc::SHUT_WR, libc::SOCK_STREAM, libc::SOL_SOCKET, libc::SO_ERROR, libc::c_int`.

## Integration Points
- This is a Miri pass-dep libc shim test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.
- It uses local libc test utilities for errno conversion, socket address construction, epoll helpers, or repeated I/O loops.

## Risks
- This is timing and readiness sensitive: edge-triggered epoll state, loopback scheduling, partial I/O, and platform-specific epoll flags can cause fragile failures if the shim readiness model changes.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.
- Platform cfgs and harness target filters are significant; running this outside its intended target can make failures meaningless.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
- Error-signal coverage: expected errno, `ErrorKind`, or Windows last-error values are part of the success criteria, not incidental diagnostics.
- Timing signal: elapsed-time assertions are present and should remain tolerant enough for Miri scheduling while still catching missing waits.
- Concurrency/async signal: scheduling, wakeups, or atomic ordering are observable parts of the test outcome.
