# Research: sources/rust/src/build_helper/src/drop_bomb/mod.rs

## Purpose

This module implements a small RAII guard that panics if it is dropped while armed, useful for enforcing that callers explicitly defuse required cleanup or completion paths.

## Important APIs and Data Structures

The key type is `DropBomb`, storing an armed flag and message as `OsString`. `DropBomb::arm` creates an armed guard, `DropBomb::defuse` marks it safe, and `Drop` panics with the message unless the current thread is already panicking.

## Control Flow

A caller arms the guard before an operation that must reach a success/cleanup point. Normal successful flow calls `defuse`; otherwise, dropping the guard at scope exit triggers a panic. During unwinding, `Drop` suppresses a second panic to avoid aborting from double panic.

## Dependencies

It depends on `std::ffi::{OsStr, OsString}` for platform-friendly messages and `std::panic::thread::panicking` behavior. Unit tests live in the sibling `tests.rs` module.

## Integration Points

Other build-helper or bootstrap code can use this guard to make incomplete operations fail loudly, especially when a missing explicit finalization would leave a bad artifact or hidden state.

## Risks

Drop-time panics are disruptive and should only guard truly mandatory flows. Forgetting to defuse in an error path can mask the original error unless the thread is already panicking. Message content must be useful because it becomes the panic reason.

## Test and Build Signals

Signals are passing `drop_bomb` unit tests: an armed bomb panics on drop, while a defused bomb does not. Downstream code should also show no unexpected panics in normal success/error flows.
