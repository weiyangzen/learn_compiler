# Research: sources/rust/tests/ui/higher-ranked/subtype/placeholder-pattern-fail.rs

## Purpose
Check that incorrect higher ranked subtyping causes an error. It belongs to the `higher-ranked subtyping` cluster and exercises subtyping, coercion, and placeholder handling for `for<'a>` function and trait types. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of structs `Inv`; functions `hr_subtype`, `simple1`, `simple2`, `main`.
- Language constructs counted in the file include `4` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `1` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `3` expected diagnostic annotation(s) mark the spans that must be rejected.
- Higher-ranked obligations are introduced through `for<...>` binders and then flow into trait selection, coercion, projection, or lifetime comparison.

## Dependencies
- self-contained Rust source using the standard prelude and compiletest harness only

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with subtyping, coercion, and placeholder handling for `for<'a>` function and trait types.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around subtyping, coercion, and placeholder handling for `for<'a>` function and trait types can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- HRTB fixtures are especially sensitive to placeholder universes, leak checking, variance, and normalization under binders.

## Test and Build Signals
- No explicit `//@` directive is present, so default UI-test behavior and any `//~` annotations carry the build signal.
- Expected diagnostics include: `ERROR mismatched types`; `ERROR: lifetime may not live long enough`.
- Local metrics: `27` line(s), `4` function(s), `0` trait(s), `0` impl block(s), and `0` macro definition(s).
