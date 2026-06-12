# Research: sources/rust/library/stdarch/crates/core_arch/src/test.rs

## Purpose

This file provides a tiny test helper layer for `core_arch`, mainly allowing assertions to work in both runtime and const-evaluation contexts. It is not an architecture implementation; it is infrastructure used by tests for intrinsics and SIMD helpers.

## Important APIs and Data Structures

- `assert_eq_rt<T: PartialEq + Debug>(a: &T, b: &T)` is a runtime assertion wrapper around `std::assert_eq!`, annotated with `#[track_caller]` for useful failure locations.
- `assert_eq_const!` is a macro with two forms. The two-argument form defines a const assertion function and dispatches through `crate::intrinsics::const_eval_select`; the variadic form falls back to `::std::assert_eq!` with the supplied message or formatting tokens.
- The generated const helper requires `T: [const] PartialEq` and uses `assert!(a == b, "...")` with expression text embedded in the message.

## Control Flow

For plain two-argument assertions, the macro creates an inline const function `assert_eq_ct`, then calls `const_eval_select` with references to both values. During const evaluation, `assert_eq_ct` is selected; at runtime, `assert_eq_rt` is selected. For assertion calls with custom messages, the macro bypasses the const path and delegates to the standard runtime assertion macro.

## Dependencies

The file imports `crate::fmt::Debug`, uses `std::assert_eq!` and `::std::assert_eq!`, relies on `crate::intrinsics::const_eval_select`, and uses the unstable `stdarch_const_helpers` const feature annotation inside the macro-generated function.

## Integration Points

`pub(crate) use assert_eq_const;` exposes the macro inside `core_arch` for modules that want a single assertion spelling compatible with const tests. The runtime helper is referenced by fully qualified path inside the macro as `$crate::core_arch::test::assert_eq_rt`, so the macro depends on this module path remaining stable.

## Risks

The macro has different behavior depending on argument shape: custom-message assertions always use the standard runtime assertion path and do not exercise the const-eval bridge. The two-argument path depends on `const_eval_select`, const trait bounds, and unstable rustc attributes, making it sensitive to compiler const-evaluation changes. Because the const failure message is based on `stringify!`, it identifies the expressions but does not print debug values.

## Test and Build Signals

This is itself test infrastructure and has no local test module. Useful build signals are successful expansion of `assert_eq_const!` in downstream `core_arch` tests and successful compilation of the `const_eval_select` call. Runtime failure locations should point at the macro call because the runtime helper is annotated with `#[track_caller]`.
