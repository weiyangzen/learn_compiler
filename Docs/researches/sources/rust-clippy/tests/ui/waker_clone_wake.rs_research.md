# Research: sources/rust-clippy/tests/ui/waker_clone_wake.rs

## Purpose
Tests replacing `cx.waker().clone().wake()` with direct wake-by-reference patterns for task contexts.

## Important APIs/Data Structures
Primary lint: `clippy::waker_clone_wake`. Uses `std::task::Context`, `Waker` access through `Context::waker`, local `Custom::wake`, and macro `mac!`.

## Control Flow
`wake` triggers diagnostics for direct and macro-wrapped `waker()` calls. `no_lint` keeps custom clone/wake, separated variables, and `wake_by_ref` controls.

## Dependencies
Depends on `std::task` and Clippy method-chain analysis.

## Integration Points
Checks that the lint identifies actual `Waker` chains rather than arbitrary `clone().wake()` method names.

## Risks
Overbroad chain matching can rewrite custom APIs or semantically different wake flows.

## Test/Build Signals
Expected `waker_clone_wake` diagnostics appear in the UI comments.
