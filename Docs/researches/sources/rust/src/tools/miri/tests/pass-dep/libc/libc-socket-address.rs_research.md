# Research: sources/rust/src/tools/miri/tests/pass-dep/libc/libc-socket-address.rs

## Purpose
Checks address resolution for localhost service 80 through `getaddrinfo` and `freeaddrinfo`, including both IPv4 and IPv6 sockaddr decoding.

## Important APIs/Data Structures
- Entry points and helpers: `main`, `test_getaddrinfo_freeaddrinfo`.
- Local data structures: no substantial custom types; the test primarily uses standard, libc, or crate-provided types.
- Important called APIs: `libc::AF_INET`, `libc::AF_INET6`, `libc::SOCK_STREAM`, `libc::addrinfo`, `libc::c_int`, `libc::freeaddrinfo`, `libc::getaddrinfo`, `libc::sockaddr_in`, `libc::sockaddr_in6`, `std/core::ffi::CString`, `std/core::mem::zeroed`, `std/core::ptr`.

## Control Flow
`main` drives the scenario by invoking `test_getaddrinfo_freeaddrinfo`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result. Socket setup/teardown is local to the helpers, with loopback or paired endpoints used to keep the test self-contained.

## Dependencies
- Test directives: `//@ignore-target: windows # No libc socket on Windows`; `//@compile-flags: -Zmiri-disable-isolation`.
- Source dependencies include local modules `libc_utils`, `utils`; imports `std::ffi::CString`, `std::ptr`, `libc_utils::*`; external crates/APIs `libc::AF_INET, libc::AF_INET6, libc::SOCK_STREAM, libc::addrinfo, libc::c_int, libc::freeaddrinfo, libc::getaddrinfo, libc::sockaddr_in, libc::sockaddr_in6`.

## Integration Points
- This is a Miri pass-dep libc shim test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.
- It uses local libc test utilities for errno conversion, socket address construction, epoll helpers, or repeated I/O loops.

## Risks
- The test assumes localhost resolves to exactly the expected loopback IPv4 and IPv6 entries, so host resolver variance is controlled by disabling isolation and comparing canonical fields.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.
- Platform cfgs and harness target filters are significant; running this outside its intended target can make failures meaningless.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
- Error-signal coverage: expected errno, `ErrorKind`, or Windows last-error values are part of the success criteria, not incidental diagnostics.
