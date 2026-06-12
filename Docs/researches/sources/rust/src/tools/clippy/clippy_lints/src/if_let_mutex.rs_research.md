# Research: sources/rust/src/tools/clippy/clippy_lints/src/if_let_mutex.rs

## Purpose
This file implements `IF_LET_MUTEX`, warning on pre-2024-edition `if let` expressions where a `Mutex::lock` in the scrutinee remains held while an arm attempts to lock the same mutex again.

## Important APIs/Data Structures
`IfLetMutex` is a `LateLintPass`. `mutex_lock_call` scans expressions for zero-argument `.lock()` method calls on `std::sync::Mutex` receivers and optionally compares the receiver against an earlier mutex expression with `eq_expr_value`.

## Control Flow
`check_expr` exits immediately on Edition 2024 or later. It recognizes HIR `if let` through `higher::IfLet`, then searches the let expression for an initial mutex lock. If found, it searches the then and else bodies for a lock on the same receiver. A diagnostic labels both the original lock and the relock site and suggests moving the lock outside the `if let`.

## Dependencies
The module depends on Clippy higher-level HIR helpers, expression traversal without closures, type diagnostic item lookup for `Mutex`, edition detection, and expression equality under a shared syntax context.

## Integration Points
This standalone pass targets a language scoping hazard that changed in Edition 2024. It integrates through Clippy's late lint pass machinery and is intentionally disabled when edition semantics remove the issue.

## Risks
The receiver equality check is syntactic/value-based and may miss aliases or wrapper methods. It only detects `.lock()` calls directly on mutex-typed receivers and ignores nested closures. Edition gating must stay aligned with Rust's `if let` rescoping behavior.

## Test/Build Signals
Tests should cover same/different mutex receivers, locks in then and else arms, nested closures, aliases, non-Mutex `.lock()` methods, and edition 2021 versus 2024 behavior.
