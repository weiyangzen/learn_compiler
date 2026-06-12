# Research: sources/rust-bindgen/bindgen/extra_assertions.rs

## Purpose

This file defines a lightweight macro for assertions that should only run in testing or CI configurations that enable the `__testing_only_extra_assertions` feature.

## Important APIs and Data Structures

- `macro_rules! extra_assert` has two forms: one for `assert!($cond)` and one for `assert!($cond, ...message...)`.
- The macro checks `cfg!(feature = "__testing_only_extra_assertions")` at runtime/compile-time constant evaluation before calling `assert!`.

## Control Flow

When invoked, the macro emits an `if cfg!(...)` guard. If the feature is enabled, the wrapped `assert!` executes. If the feature is disabled, the assertion condition is not evaluated.

## Dependencies

The macro has no imports and depends only on Rust's built-in `cfg!` and `assert!` macros.

## Integration Points

`codegen/mod.rs` uses `extra_assert!` in template instantiation fallback logic to assert expected opacity only under extra assertion builds. Other modules can use it after the macro is included in the crate.

## Risks

- Because the condition is not evaluated unless the feature is enabled, side effects inside assertion expressions would disappear in normal builds; callers should keep expressions side-effect free.
- The macro is intentionally not a substitute for invariants required in production.

## Test/Build Signals

There are no local tests. Signal comes from CI or test builds that enable `__testing_only_extra_assertions`; those builds will fail on violated extra invariants while normal builds skip them.
