# Research: sources/rust/tests/ui/impl-trait/feature-self-return-type.rs

## Purpose
This test checks that we emit the correct borrowck error when `Self` or a projection is used as a return type. See #61949 for context. It belongs to the ``impl Trait` behavior` cluster and exercises opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `FooLike`, `Trait`; structs `Foo`; type aliases `Output`, `Assoc`; functions `new`, `foo`, `make_assoc`, `usage`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `3` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `3` expected diagnostic annotation(s) mark the spans that must be rejected.

## Dependencies
- notable `use` paths include `super::*`
- edition directive: `2018`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- Compiletest directives present: `//@ edition:2018`.
- Expected diagnostics include: `ERROR \`bar\` does not live long enough`; `ERROR \`y\` does not live long enough`.
- Local metrics: `101` line(s), `5` function(s), `2` trait(s), `0` impl block(s), and `0` macro definition(s).
