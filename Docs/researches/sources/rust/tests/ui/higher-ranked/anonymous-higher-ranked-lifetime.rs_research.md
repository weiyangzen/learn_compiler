# Research: sources/rust/tests/ui/higher-ranked/anonymous-higher-ranked-lifetime.rs

## Purpose
! Diagnostics test to check that higher-ranked lifetimes are properly named when being pretty ! printed in diagnostics. ! ! Issue: <https://github.com/rust-lang/rust/issues/44887> ! PR: <https://github.com/rust-lang/rust/pull/44888>. It belongs to the `higher-ranked lifetime behavior` cluster and exercises late-bound lifetimes, `for<'a>` binders, function pointer coercions, and trait solver obligations. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of functions `main`, `f1`, `f2`, `f3`, `f4`, `f5`, `g1`, `g2`, `g3`, `g4`, `h1`, `h2`.
- Language constructs counted in the file include `6` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `11` closure literal(s).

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
- Local metrics: `36` line(s), `12` function(s), `0` trait(s), `0` impl block(s), and `0` macro definition(s).
