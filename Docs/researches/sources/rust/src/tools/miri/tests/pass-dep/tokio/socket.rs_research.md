# Research: sources/rust/src/tools/miri/tests/pass-dep/tokio/socket.rs

## Purpose
Linux-only Tokio TCP coverage for accept/connect, async read/write, and an echo-server interaction.

## Important APIs/Data Structures
- Entry points and helpers: `main`, `test_accept_and_connect`, `test_read_write`, `test_echo_server`.
- Local data structures: no substantial custom types; the test primarily uses standard, libc, or crate-provided types.
- Constants/statics: `TEST_BYTES`.
- Important called APIs: `tokio::io::`, `tokio::main`, `tokio::net::`, `tokio::spawn`, `tokio::sync::oneshot::channel`.

## Control Flow
`main` drives the scenario by invoking `test_accept_and_connect`, `test_read_write`, `test_echo_server`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result. It also creates additional threads or tasks, so synchronization/wakeup order is part of the tested behavior. Socket setup/teardown is local to the helpers, with loopback or paired endpoints used to keep the test self-contained.

## Dependencies
- Test directives: `//@only-target: linux # We only support tokio on Linux`; `//@compile-flags: -Zmiri-disable-isolation`.
- Source dependencies include imports `tokio::io::{self, AsyncReadExt, AsyncWriteExt}`, `tokio::net::{TcpListener, TcpStream}`; external crates/APIs `tokio::io::, tokio::main, tokio::net::, tokio::spawn, tokio::sync::oneshot::channel`.

## Integration Points
- This is a Miri pass-dep Tokio integration test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.
- It exercises Tokio runtime support under Miri rather than hand-written executor logic.

## Risks
- Loopback sockets plus async scheduling make this sensitive to reactor readiness, partial reads/writes, and isolation-disabled networking.
- Platform cfgs and harness target filters are significant; running this outside its intended target can make failures meaningless.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
- Concurrency/async signal: scheduling, wakeups, or atomic ordering are observable parts of the test outcome.
