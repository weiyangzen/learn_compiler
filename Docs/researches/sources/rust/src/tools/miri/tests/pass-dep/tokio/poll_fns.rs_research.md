# Research: sources/rust/src/tools/miri/tests/pass-dep/tokio/poll_fns.rs

## Purpose
Exercises Tokio `AsyncFd` readiness polling over a Unix socketpair with custom wakers, manual drain logic, and timeout checks.

## Important APIs/Data Structures
- Entry points and helpers: `socketpair`, `drain`, `main`, `the_test`.
- Local data structures: `TestWaker`, `TestWakerInner`.
- Important called APIs: `libc::AF_UNIX`, `libc::F_SETFL`, `libc::O_NONBLOCK`, `libc::SOCK_STREAM`, `libc::fcntl`, `libc::socketpair`, `tokio::io::unix::AsyncFd`, `tokio::join`, `tokio::pin`, `tokio::runtime::Builder::new_current_thread`, `tokio::select`, `tokio::spawn`, `tokio::sync::Barrier::new`, `tokio::task::yield_now`, `tokio::time::sleep`, `std/core::fs::File`, `std/core::future::poll_fn`, `std/core::io::`, `std/core::os::fd::FromRawFd`, `std/core::sync::Arc`, `std/core::sync::atomic::`, `std/core::task::`, `std/core::task::Poll`, `std/core::time::Duration`.

## Control Flow
`main` drives the scenario by invoking `new_current_thread`, `enable_all`, `build`, `unwrap`, `block_on`, `the_test`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result. It also creates additional threads or tasks, so synchronization/wakeup order is part of the tested behavior. Socket setup/teardown is local to the helpers, with loopback or paired endpoints used to keep the test self-contained. Atomic operations are intentionally sequenced to expose ordering guarantees rather than only final values.

## Dependencies
- Test directives: `//@only-target: linux # We only support tokio on Linux`.
- Source dependencies include imports `std::fs::File`, `std::io::{ErrorKind, Read, Write}`, `std::os::fd::FromRawFd`, `std::sync::Arc`, `std::sync::atomic::{AtomicBool, Ordering}`, `std::task::{Context, Waker}`, `std::time::Duration`, `futures::poll`; external crates/APIs `libc::AF_UNIX, libc::F_SETFL, libc::O_NONBLOCK, libc::SOCK_STREAM, libc::fcntl, libc::socketpair`, `tokio::io::unix::AsyncFd, tokio::join, tokio::pin, tokio::runtime::Builder::new_current_thread, tokio::select, tokio::spawn, tokio::sync::Barrier::new, tokio::task::yield_now`.

## Integration Points
- This is a Miri pass-dep Tokio integration test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.
- It exercises Tokio runtime support under Miri rather than hand-written executor logic.

## Risks
- The test is sensitive to readiness clearing, nonblocking socket flags, custom waker state, and timeouts when readiness is not delivered.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.
- Platform cfgs and harness target filters are significant; running this outside its intended target can make failures meaningless.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
- Error-signal coverage: expected errno, `ErrorKind`, or Windows last-error values are part of the success criteria, not incidental diagnostics.
- Timing signal: elapsed-time assertions are present and should remain tolerant enough for Miri scheduling while still catching missing waits.
- Concurrency/async signal: scheduling, wakeups, or atomic ordering are observable parts of the test outcome.
