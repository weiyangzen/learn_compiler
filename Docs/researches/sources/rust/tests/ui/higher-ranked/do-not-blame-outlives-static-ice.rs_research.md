# Research: sources/rust/tests/ui/higher-ranked/do-not-blame-outlives-static-ice.rs

## Purpose
Regression test for #146467. It belongs to the `higher-ranked lifetime behavior` cluster and exercises late-bound lifetimes, `for<'a>` binders, function pointer coercions, and trait solver obligations. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Trait`; functions `f`, `main`.
- Language constructs counted in the file include `1` higher-ranked binder occurrence(s), `1` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `2` expected diagnostic annotation(s) mark the spans that must be rejected.
- Higher-ranked obligations are introduced through `for<...>` binders and then flow into trait selection, coercion, projection, or lifetime comparison.

## Dependencies
- compile flags: `-Zdeduplicate-diagnostics=yes`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with late-bound lifetimes, `for<'a>` binders, function pointer coercions, and trait solver obligations.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around late-bound lifetimes, `for<'a>` binders, function pointer coercions, and trait solver obligations can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- HRTB fixtures are especially sensitive to placeholder universes, leak checking, variance, and normalization under binders.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- Compiletest directives present: `//@ compile-flags: -Zdeduplicate-diagnostics=yes`.
- Expected diagnostics include: `ERROR implementation of \`Trait\` is not general enough`; `ERROR higher-ranked subtype error`.
- Local metrics: `12` line(s), `2` function(s), `1` trait(s), `0` impl block(s), and `0` macro definition(s).
