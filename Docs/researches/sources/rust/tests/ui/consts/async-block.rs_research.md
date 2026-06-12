# Research: sources/rust/tests/ui/consts/async-block.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `async block`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `const _` is declared in `const _: i32 = { core::mem::ManuallyDrop::new(async { 0 }); 4 };`.
- `static _FUT` is declared in `static _FUT: &(dyn Future<Output = ()> + Sync) = &async {};`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 named const item(s).
- defines 1 static item(s).

## Dependencies
- `use std::future::Future;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Revision-specific directives mean compiletest runs the file under multiple configurations.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ edition:2018`; `//@ revisions: with_feature without_feature`; `//@[with_feature] check-pass`; `#![cfg_attr(with_feature, feature(const_async_blocks))]`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
