# Research: sources/rust/src/tools/miri/tests/pass/shims/socket-no-blocking.rs

## Purpose
Exercises Miri socket shims and networking-related standard-library behavior. The source is 92 line(s) long and contains 3 assertion site(s), 0 unsafe marker(s), 1 loop keyword occurrence(s), and 1 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`, `test_accept_nonblock`, `test_send_recv_nonblock`. statics/constants: `TEST_BYTES`. The notable runtime/API surface is thread spawning; TCP networking; Windows-specific APIs. Important call sites or helper names include `test_accept_nonblock`, `test_send_recv_nonblock`, `bind`, `unwrap`, `set_nonblocking`, `local_addr`, `accept`, `unwrap_err`, `kind`, `spawn`, `let`, `connect`, `join`, `yield_now`, `write_all`, `len`, `read_exact`, `read`, and 2 more; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 3 assertion site(s) encode the expected result; 1 loop keyword occurrence(s) drive repeated interpreter steps; 1 match expression(s) cover pattern or enum-sensitive control flow; 1 explicit panic path(s) exercise unwind behavior; spawned work joins back into the main test thread. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::io::{ErrorKind, Read, Write}`, `std::net::{TcpListener, TcpStream}`, `std::thread`. no crate-level feature gate is visible in the file. test directives: `ignore-target: windows # No libc socket on Windows`, `compile-flags: -Zmiri-disable-isolation -Zmiri-fixed-schedule`. runtime/library surface: standard library; Miri-specific configuration. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri shim pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. It also connects standard-library calls to Miri shim implementations rather than the host process directly. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
threading behavior relies on the deterministic scheduling and synchronization model Miri exposes; panic assertions can change when panic strategy, payload type, or diagnostic formatting changes. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; compiletest honors the listed directives and flags; shimmed standard-library calls complete without unsupported-operation diagnostics. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
