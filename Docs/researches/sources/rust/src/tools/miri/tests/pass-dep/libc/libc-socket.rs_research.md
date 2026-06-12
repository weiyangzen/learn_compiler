# Research: sources/rust/src/tools/miri/tests/pass-dep/libc/libc-socket.rs

## Purpose
Provides broad TCP socket coverage for Miri: create/close, bind/listen, connect/accept, send/recv/read/write, vectored I/O, sockname/peername, shutdown, and sockopt truncation.

## Important APIs/Data Structures
- Entry points and helpers: `main`, `test_create_close`, `test_create_close_tcp`, `test_bind_ipv4`, `test_bind_ipv4_reuseaddr`, `test_set_reuseaddr_invalid_len`, `test_bind_ipv4_nosigpipe`, `test_set_nosigpipe_invalid_len`, `test_bind_ipv4_invalid_addr_len`, `test_bind_ipv6`, `test_listen`, `test_accept_connect`, `test_connect_error`, `test_send_peek_recv`, `test_write_read`, `test_readv`, `test_writev`, `test_getsockname_ipv4`, `test_getsockname_ipv4_random_port`, `test_getsockname_ipv4_unbound`, `test_getsockname_ipv4_connect`, `test_getsockname_ipv6`, `test_getpeername_ipv4`, `test_getpeername_ipv6`, and 4 more helper(s).
- Local data structures: no substantial custom types; the test primarily uses standard, libc, or crate-provided types.
- Constants/statics: `TEST_BYTES`.
- Important called APIs: `libc::AF_INET`, `libc::AF_INET6`, `libc::EINVAL`, `libc::F_GETFL`, `libc::IPPROTO_IP`, `libc::IPPROTO_TCP`, `libc::IP_TTL`, `libc::MSG_PEEK`, `libc::O_NONBLOCK`, `libc::SHUT_RD`, `libc::SHUT_RDWR`, `libc::SHUT_WR`, `libc::SOCK_STREAM`, `libc::SOL_SOCKET`, `libc::SO_NOSIGPIPE`, `libc::SO_REUSEADDR`, `libc::bind`, `libc::c_int`, `std/core::io::ErrorKind`, `std/core::mem::MaybeUninit::`, `std/core::time::Duration`.

## Control Flow
`main` drives the scenario by invoking `test_create_close`, `test_create_close_tcp`, `test_bind_ipv4`, `test_bind_ipv4_reuseaddr`, `test_set_reuseaddr_invalid_len`, `any`, `test_bind_ipv4_nosigpipe`, `test_set_nosigpipe_invalid_len`, `test_bind_ipv4_invalid_addr_len`, `test_bind_ipv6`, `test_listen`, `test_accept_connect`, `test_connect_error`, `test_send_peek_recv`, `test_write_read`, `test_readv`, `test_writev`, `test_getsockname_ipv4`, `test_getsockname_ipv4_random_port`, `test_getsockname_ipv4_unbound` and 8 additional helper(s). Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result. It also creates additional threads or tasks, so synchronization/wakeup order is part of the tested behavior. Socket setup/teardown is local to the helpers, with loopback or paired endpoints used to keep the test self-contained.

## Dependencies
- Test directives: `//@ignore-target: windows # No libc socket on Windows`; `//@compile-flags: -Zmiri-disable-isolation`.
- Source dependencies include local modules `libc_utils`, `utils`; imports `std::io::ErrorKind`, `std::time::Duration`, `std::{ptr, thread}`, `libc_utils::*`; external crates/APIs `libc::AF_INET, libc::AF_INET6, libc::EINVAL, libc::F_GETFL, libc::IPPROTO_IP, libc::IPPROTO_TCP, libc::IP_TTL, libc::MSG_PEEK, libc::O_NONBLOCK, libc::SHUT_RD, libc::SHUT_RDWR, libc::SHUT_WR`.

## Integration Points
- This is a Miri pass-dep libc shim test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.
- It uses local libc test utilities for errno conversion, socket address construction, epoll helpers, or repeated I/O loops.

## Risks
- The major risks are platform socket-option differences, loopback timing, partial I/O, and preserving exact errno/ErrorKind mappings for invalid lengths and connection failures.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.
- Platform cfgs and harness target filters are significant; running this outside its intended target can make failures meaningless.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
- Error-signal coverage: expected errno, `ErrorKind`, or Windows last-error values are part of the success criteria, not incidental diagnostics.
- Timing signal: elapsed-time assertions are present and should remain tolerant enough for Miri scheduling while still catching missing waits.
- Concurrency/async signal: scheduling, wakeups, or atomic ordering are observable parts of the test outcome.
