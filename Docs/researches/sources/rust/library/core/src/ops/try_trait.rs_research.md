# Research: sources/rust/library/core/src/ops/try_trait.rs

## Purpose

`try_trait.rs` defines the unstable `Try` v2 traits that power the `?` operator and `try {}` blocks. It separates successful output values from residual short-circuit values and provides helper types used by iterator internals and experimental yeet syntax.

## Important APIs/Data Structures

- `Try`: const lang-item trait with associated `Output`, `Residual`, `from_output`, and `branch`.
- `FromResidual<R>`: converts a residual into a compatible try type.
- `Residual<O>`: maps a residual and desired output type back to its canonical try type.
- `from_yeet<T, Y>` lang-item helper for yeet desugaring.
- `residual_into_try_type<R, O>` lang-item helper for `try {}` block desugaring.
- Crate-private `ChangeOutputType<T, V>` type alias.
- Crate-private `NeverShortCircuit<T>` and `NeverShortCircuitResidual`.
- Public unstable `Yeet<T>` residual wrapper.

## Control Flow

The `?` operator conceptually calls `Try::branch`. `ControlFlow::Continue(output)` becomes the expression value, while `ControlFlow::Break(residual)` is converted through `FromResidual::from_residual` and returned to the caller. `Try::from_output` wraps a final non-short-circuit value, especially for `try {}` blocks and `try_fold`-style accumulation.

`Residual` and `residual_into_try_type` let `try {}` choose the result type from the residual and block output rather than only from contextual type inference. `NeverShortCircuit` is an internal adapter whose `branch` always continues, allowing infallible fold/rfold methods to reuse fallible `try_fold` implementations without real short-circuiting.

## Dependencies

The file depends on `crate::marker::Destruct` and `crate::ops::ControlFlow`. It also depends heavily on compiler desugaring, lang items, const trait gates, diagnostic `on_unimplemented` messages, and residual impls supplied by `Option`, `Result`, `ControlFlow`, and other try-like types.

## Integration Points

Iterator adapters such as `try_fold` use `Try` generically. `control_flow.rs` implements these traits for `ControlFlow`. `ops::mod.rs` reexports `Try`, `FromResidual`, `Residual`, `Yeet`, `ChangeOutputType`, and `NeverShortCircuit` at the appropriate public or crate-private visibility. Compiler diagnostics use this file's specialized messages for invalid `?` usage in `Result`, `Option`, and `ControlFlow` contexts.

## Risks

Residual coloring is critical. If a type uses an overly broad residual, `?` can permit unintended interconversion between unrelated control-flow domains. Diagnostic rules are complex and must stay aligned with compiler desugaring names. `NeverShortCircuitResidual` must remain uninhabited so the adapter cannot actually break. The unstable `Yeet` and `try {}` helpers are compiler-facing and can break language experiments if their lang-item contracts drift.

## Test/Build Signals

Signals include UI tests for `?` on `Result`, `Option`, `ControlFlow`, and incompatible return types; generic `Try` tests for `try_fold`-like functions; `try {}` block inference tests; const-try gate tests; and internal iterator tests exercising `NeverShortCircuit`. Feature-gate coverage should include `try_trait_v2`, `try_trait_v2_residual`, `try_trait_v2_yeet`, and yeet desugaring details.
