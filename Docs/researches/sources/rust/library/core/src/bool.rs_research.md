# Research: sources/rust/library/core/src/bool.rs

## Purpose

`bool.rs` defines inherent convenience methods on the primitive `bool`. These methods convert a boolean into `Option` or, behind an unstable feature, `Result<(), E>`, with eager and lazy variants.

## Important APIs and Data Structures

- `bool::then_some<T>(self, t: T) -> Option<T>` returns `Some(t)` for `true` and `None` for `false`; its argument is evaluated eagerly.
- `bool::then<T, F>(self, f: F) -> Option<T>` calls `f` only for `true`.
- Unstable `bool::ok_or<E>(self, err: E) -> Result<(), E>` returns `Ok(())` for `true` and `Err(err)` for `false`; its argument is eager.
- Unstable `bool::ok_or_else<E, F>(self, f: F) -> Result<(), E>` calls `f` only for `false`.
- Const forms use `Destruct` and const closure bounds under `const_bool`.

## Control Flow

Each method is a direct `if self` branch. `then_some` and `ok_or` receive already evaluated values and select the corresponding wrapper. `then` and `ok_or_else` receive closures and call them only on the branch that needs a produced value.

## Dependencies

The file depends only on `crate::marker::Destruct` for const-generic destruction bounds. It uses `Option` and `Result` from the language/core prelude and compiler attributes for stability, diagnostics, and const feature gating.

## Integration Points

These are inherent methods on the `bool` primitive, so they are available anywhere `core` bool methods are in scope. `then` has a diagnostic item name used by compiler diagnostics. The unstable result conversion APIs are feature-gated under `bool_to_result`.

## Risks

The main behavioral distinction is eager versus lazy evaluation. Changing that would break side-effect and performance expectations. The result methods are unstable, so their exact naming and return shape can still change, but const bounds must stay compatible with const evaluation. Because these are primitive inherent methods, additions or changes have broad method-resolution impact.

## Test and Build Signals

Signals include tests for true and false branches, side-effect tests distinguishing eager from lazy evaluation, const-evaluation tests under `const_bool`, diagnostic tests for `bool_then`, and feature-gated tests for `bool_to_result`.
