# Research: sources/rust-clippy/clippy_lints/src/if_let_mutex.rs

## Purpose

`if_let_mutex.rs` detects pre-2024-edition `if let` expressions where a `Mutex::lock` in the scrutinee remains live while the then or else branch locks the same mutex again.

## Important APIs/Data Structures

The pass is `IfLetMutex`. The helper `mutex_lock_call` recognizes zero-argument `.lock()` method calls on diagnostic `Mutex` types and optionally compares the receiver with the original mutex expression using `eq_expr_value`.

## Control Flow

`check_expr` returns immediately for edition 2024 and later. For earlier editions, it uses `higher::IfLet` to decompose the expression, searches the let expression for a mutex lock, then searches both branches for another lock on the same receiver without entering closures. If found, it emits labels on the original and repeated lock sites with a help message.

## Dependencies

Dependencies include higher-level if-let matching, expression visitors without closures, diagnostic item symbols, type checking, expression equality, edition detection, and late lint diagnostics.

## Integration Points

This correctness lint is edition-sensitive because Rust 2024 changed if-let temporary scoping. It integrates with Clippy's typed expression traversal.

## Risks

False positives are reduced by same-receiver comparison, but expression equality can miss aliasing or wrapper cases. The lint intentionally does not run in edition 2024 where the underlying temporary-lifetime hazard was addressed.

## Test/Build Signals

Tests should cover same mutex in else and then branches, different mutexes, nested expressions, closures, edition 2021 vs 2024, `std::sync::Mutex` diagnostic resolution, and macro-expanded code.
