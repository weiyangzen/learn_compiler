# Research: sources/rust/library/std/tests/sync/mpmc.rs

## Purpose
This file tests the unstable multi-producer, multi-consumer channel API in `std::sync::mpmc`, including cloned senders and receivers, disconnect behavior, stress paths, timeouts, iterators, and historical regressions.

## Important APIs/Data Structures
It imports `std::sync::mpmc::*`, `Duration`, `Instant`, environment access, and threads. `stress_factor()` reads `RUST_TEST_STRESS` to scale stress loops. Core API coverage includes `channel`, `Sender::send`, `Receiver::recv`, `try_recv`, `recv_timeout`, receiver cloning, sender cloning, `iter`, `try_iter`, and owned/borrowed `into_iter`.

## Control Flow
Smoke tests send and receive simple values. Disconnect tests drop senders or receivers and assert errors. Stress tests send thousands of values across threads. Multi-consumer tests clone receivers and assert messages are distributed. Timeout tests alternate between timeout and successful receive, including very long timeouts. Iterator tests drain channels or break early. Regression tests cover receiver destruction with active senders and issue-specific drop/clone races.

## Dependencies
The file depends on real threads, timers, and the unstable `mpmc_channel` feature enabled by the sync test root. It is cfg-disabled as a module on no-thread targets by `sync/lib.rs`.

## Integration Points
It exercises the channel implementation with scheduler behavior, timeout clocks, clone/drop reference counting, and iterator adapters.

## Risks
Concurrent tests can be timing-sensitive, especially timeout and race-regression cases. Message ordering across cloned receivers is constrained only by channel semantics, so tests must avoid assuming more than the API guarantees.

## Test/Build Signals
Passing assertions confirm correct send/receive, disconnect, timeout, clone, iterator, and regression behavior. `RUST_TEST_STRESS` can increase stress coverage.
