# Research: sources/rust/library/std/tests/sync/mpsc.rs

## Purpose
This file tests the unbounded `std::sync::mpsc` channel API across basic use, cloned senders, disconnects, timeouts, iterators, stress paths, and historical regressions.

## Important APIs/Data Structures
It uses `channel`, `Sender`, `Receiver`, `send`, `recv`, `try_recv`, `recv_timeout`, `TryRecvError`, `RecvTimeoutError`, iterators, `Duration`, `Instant`, and threads. `stress_factor()` uses `RUST_TEST_STRESS` for loop scaling.

## Control Flow
Smoke tests verify one-message and cloned-sender delivery. Drop tests check sender and receiver closure errors. Stress tests push thousands of messages from one or many threads. Timeout tests distinguish `Timeout` from `Disconnected` and verify elapsed time. Iterator tests cover `iter`, breaking early, `try_iter`, owned `into_iter`, and borrowed `into_iter`. Regression tests cover receiver destruction with active senders and known issues 32114 and 39364.

## Dependencies
The file depends on `std::sync::mpsc::*`, `std::time::{Duration, Instant}`, `std::{env, thread}`, and thread support from the sync test root.

## Integration Points
It tests channel behavior with the scheduler, timeout clock, sender clone/drop reference counts, and iterator adapters. It also indirectly exercises boxed payload drop behavior.

## Risks
Timeout tests can be sensitive to slow or overloaded systems, so many use loops or generous waits. Stress counts are reduced under Miri. Some tests intentionally spawn threads without joining because the channel outcome is the tested synchronization.

## Test/Build Signals
Runtime assertions on values and error variants are the main signals. `RUST_TEST_STRESS` increases concurrency pressure; Miri cfg lowers counts.
