# Research: sources/rust/tests/ui/higher-ranked/higher-ranked-invalid-bounds.rs

## Purpose
! Tests invalid lifetime bounds and generic parameters in higher-ranked types. It belongs to the `higher-ranked lifetime behavior` cluster and exercises late-bound lifetimes, `for<'a>` binders, function pointer coercions, and trait solver obligations. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of type aliases `A`, `B`, `C`, `D`, `E`; functions `main`.
- Language constructs counted in the file include `5` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Higher-ranked obligations are introduced through `for<...>` binders and then flow into trait selection, coercion, projection, or lifetime comparison.

## Dependencies
- self-contained Rust source using the standard prelude and compiletest harness only

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with late-bound lifetimes, `for<'a>` binders, function pointer coercions, and trait solver obligations.

## Risks
- Compiler changes around late-bound lifetimes, `for<'a>` binders, function pointer coercions, and trait solver obligations can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- HRTB fixtures are especially sensitive to placeholder universes, leak checking, variance, and normalization under binders.

## Test and Build Signals
- No explicit `//@` directive is present, so default UI-test behavior and any `//~` annotations carry the build signal.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `9` line(s), `1` function(s), `0` trait(s), `0` impl block(s), and `0` macro definition(s).
