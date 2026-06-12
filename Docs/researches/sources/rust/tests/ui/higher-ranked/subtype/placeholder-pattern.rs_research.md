# Research: sources/rust/tests/ui/higher-ranked/subtype/placeholder-pattern.rs

## Purpose
Check that higher ranked subtyping correctly works when using placeholder patterns. It belongs to the `higher-ranked subtyping` cluster and exercises subtyping, coercion, and placeholder handling for `for<'a>` function and trait types. The compiletest mode is `check-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of functions `hr_subtype`, `simple`, `main`.
- Language constructs counted in the file include `4` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `1` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Higher-ranked obligations are introduced through `for<...>` binders and then flow into trait selection, coercion, projection, or lifetime comparison.

## Dependencies
- self-contained Rust source using the standard prelude and compiletest harness only

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with subtyping, coercion, and placeholder handling for `for<'a>` function and trait types.

## Risks
- Compiler changes around subtyping, coercion, and placeholder handling for `for<'a>` function and trait types can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- HRTB fixtures are especially sensitive to placeholder universes, leak checking, variance, and normalization under binders.

## Test and Build Signals
- Compiletest directives present: `//@ check-pass`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `18` line(s), `3` function(s), `0` trait(s), `0` impl block(s), and `0` macro definition(s).
