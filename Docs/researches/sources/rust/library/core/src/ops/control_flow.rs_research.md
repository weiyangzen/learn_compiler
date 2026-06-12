# Research: sources/rust/library/core/src/ops/control_flow.rs

## Purpose

`control_flow.rs` defines `ControlFlow`, a small enum for callbacks and traversals that can either continue with a value or break early with a value. It also integrates `ControlFlow` with the unstable `Try` v2 machinery so the `?` operator can propagate `Break`.

## Important APIs/Data Structures

- `ControlFlow<B, C = ()>` with variants `Continue(C)` and `Break(B)`.
- `Try` impl using `Output = C` and residual `ControlFlow<B, Infallible>`.
- `FromResidual` and `Residual` impls for `ControlFlow` residual conversion.
- Query and extraction methods: `is_break`, `is_continue`, `break_value`, `continue_value`.
- Result conversion methods: `break_ok` and `continue_ok`.
- Mapping methods: `map_break` and `map_continue`.
- `into_value` for `ControlFlow<T, T>`.
- Internal adapters `from_try` and `into_try` for iterator adapters.

## Control Flow

Normal operation is an explicit two-way branch. `Continue` carries the value used by the next stage; `Break` carries the early-exit reason or result. The `Try::branch` impl maps `Continue(c)` to `ControlFlow::Continue(c)` and maps `Break(b)` to a nested residual `ControlFlow::Break(ControlFlow::Break(b))`. `FromResidual` unwraps that residual back into `Break(b)`.

The helper methods are simple pattern matches. `break_value` and `continue_value` convert one side to `Some` and discard the other as `None`. `break_ok` and `continue_ok` expose either side as the `Ok` value depending on caller intent. `map_break` and `map_continue` transform only one variant and leave the other untouched.

## Dependencies

The file depends on `crate::convert::Infallible`, `crate::marker::Destruct`, and `crate::ops` traits from `try_trait.rs`. Its behavior also depends on compiler desugaring of `?`, `try {}` blocks, and const trait support.

## Integration Points

Iterator methods such as `try_fold` and `try_for_each` are primary consumers. Tree visitors, graph traversals, parser walkers, and compiler visitors use `ControlFlow` as a readable alternative to boolean stop flags. `try_trait.rs` and this file are mutually integrated through the `Try`, `FromResidual`, and `Residual` impls. `ops::mod.rs` reexports `ControlFlow` as stable API.

## Risks

The residual type must remain distinct from `Result` and `Option` residuals so `?` does not accidentally convert unrelated early-exit categories. The enum variant order is intentionally chosen for no-op conversion with `Result<B, A>` in the `Try` implementation, so representation-sensitive assumptions should not be changed casually. Const stabilization of methods must account for live-drop behavior when consuming generic values.

## Test/Build Signals

Signals include doctests for traversal examples, UI tests for `?` in functions returning `ControlFlow`, const tests for stable methods, and iterator tests that short-circuit with `Break`. Type-checking tests should verify that `ControlFlow` break types do not silently convert the way `Result` errors can.
