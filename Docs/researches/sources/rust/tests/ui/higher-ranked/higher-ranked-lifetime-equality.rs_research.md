# Research: sources/rust/tests/ui/higher-ranked/higher-ranked-lifetime-equality.rs

## Purpose
A regression test for #97156. It belongs to the `higher-ranked lifetime behavior` cluster and exercises late-bound lifetimes, `for<'a>` binders, function pointer coercions, and trait solver obligations. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of structs `Foo`; type aliases `One`, `Two`; functions `deref`, `new`, `main`.
- Language constructs counted in the file include `2` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `1` `match` expression(s), `0` assertion macro call(s), and `1` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `2` expected diagnostic annotation(s) mark the spans that must be rejected.
- Higher-ranked obligations are introduced through `for<...>` binders and then flow into trait selection, coercion, projection, or lifetime comparison.

## Dependencies
- notable `use` paths include `std::any::Any`, `std::marker::PhantomData`, `my_api::*`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with late-bound lifetimes, `for<'a>` binders, function pointer coercions, and trait solver obligations.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around late-bound lifetimes, `for<'a>` binders, function pointer coercions, and trait solver obligations can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Unsafe code or unsafe traits in the fixture may mask whether a failure comes from the target feature or from safety-checking changes.
- HRTB fixtures are especially sensitive to placeholder universes, leak checking, variance, and normalization under binders.

## Test and Build Signals
- No explicit `//@` directive is present, so default UI-test behavior and any `//~` annotations carry the build signal.
- Expected diagnostics include: `ERROR mismatched types [E0308]`.
- Local metrics: `38` line(s), `3` function(s), `0` trait(s), `0` impl block(s), and `0` macro definition(s).
