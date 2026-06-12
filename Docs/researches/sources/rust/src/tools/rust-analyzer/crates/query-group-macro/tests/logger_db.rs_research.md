# Research: sources/rust/src/tools/rust-analyzer/crates/query-group-macro/tests/logger_db.rs

## Purpose
This file provides a reusable Salsa database implementation for macro integration tests. It records selected Salsa events and exposes helpers for asserting logs.

## Important APIs/Data Structures
`LoggerDb` is a `#[salsa_macros::db]` database with `salsa::Storage<Self>` and a shared `Logger`. `Logger` wraps `Arc<Mutex<Vec<String>>>`. `LoggerDb::push_log` appends custom messages, and `LoggerDb::assert_logs` drains and checks logs against an `expect_test::Expect`.

## Control Flow
`Default` constructs Salsa storage with an event callback that records selected event kinds: execution, cancellation checks, memo validation, and stale-output discard events. Tests instantiate `LoggerDb`, execute generated queries, and call `assert_logs` to compare and clear accumulated events.

## Dependencies
It depends on `salsa`, `salsa-macros`, standard synchronization primitives, and `expect-test` for assertions.

## Integration Points
All query-group macro tests that care about runtime behavior import this helper. It integrates generated macro code with actual Salsa storage, making event traces observable without building a custom database per test.

## Risks
The logger locks a mutex inside Salsa event callbacks; if future callbacks are emitted from contexts that hold conflicting locks, tests could deadlock. Exact event formatting is fragile across Salsa changes. `assert_logs` takes `&self` but mutates the inner vector via mutex, so concurrent assertions would interfere with each other.

## Test/Build Signals
The local `test_logger_db` confirms custom log insertion and assertion draining work, and it suppresses dead-code concerns. Broader test success indicates the helper remains compatible with generated database impls.
