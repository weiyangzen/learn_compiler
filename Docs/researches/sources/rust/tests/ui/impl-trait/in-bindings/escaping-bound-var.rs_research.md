# Research: sources/rust/tests/ui/impl-trait/in-bindings/escaping-bound-var.rs

## Purpose
This file is a diagnostic UI test Rust UI test for `impl Trait` in associated type bindings. It belongs to the ``impl Trait` in associated type bindings` cluster and exercises opaque types nested in binding syntax, lifetime capture, nesting, and trait failure diagnostics. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Foo`; type aliases `Out`; functions `main`.
- Language constructs counted in the file include `1` higher-ranked binder occurrence(s), `2` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![feature(impl_trait_in_bindings)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `1` expected diagnostic annotation(s) mark the spans that must be rejected.
- Higher-ranked obligations are introduced through `for<...>` binders and then flow into trait selection, coercion, projection, or lifetime comparison.

## Dependencies
- unstable feature gates: `impl_trait_in_bindings`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with opaque types nested in binding syntax, lifetime capture, nesting, and trait failure diagnostics.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around opaque types nested in binding syntax, lifetime capture, nesting, and trait failure diagnostics can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- HRTB fixtures are especially sensitive to placeholder universes, leak checking, variance, and normalization under binders.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- No explicit `//@` directive is present, so default UI-test behavior and any `//~` annotations carry the build signal.
- Expected diagnostics include: `ERROR cannot capture late-bound lifetime in \`impl Trait\` in binding`.
- Local metrics: `14` line(s), `1` function(s), `1` trait(s), `0` impl block(s), and `0` macro definition(s).
