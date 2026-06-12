# Research: sources/rust/tests/ui/impl-trait/apit/impl-generic-mismatch-ab.rs

## Purpose
This file is a diagnostic UI test Rust UI test for argument-position `impl Trait`. It belongs to the `argument-position `impl Trait`` cluster and exercises generic argument inference, parameter lowering, and diagnostics for APIT signatures. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Foo`; functions `foo`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `3` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `1` expected diagnostic annotation(s) mark the spans that must be rejected.

## Dependencies
- notable `use` paths include `std::fmt::Debug`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with generic argument inference, parameter lowering, and diagnostics for APIT signatures.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around generic argument inference, parameter lowering, and diagnostics for APIT signatures can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- No explicit `//@` directive is present, so default UI-test behavior and any `//~` annotations carry the build signal.
- Expected diagnostics include: `ERROR method \`foo\` has an incompatible type for trait`.
- Local metrics: `12` line(s), `2` function(s), `1` trait(s), `0` impl block(s), and `0` macro definition(s).
