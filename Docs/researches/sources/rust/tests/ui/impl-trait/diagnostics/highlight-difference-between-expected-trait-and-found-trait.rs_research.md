# Research: sources/rust/tests/ui/impl-trait/diagnostics/highlight-difference-between-expected-trait-and-found-trait.rs

## Purpose
This file is a diagnostic UI test Rust UI test for `impl Trait` diagnostics. It belongs to the ``impl Trait` diagnostics` cluster and exercises error reporting for opaque return types, dyn compatibility, and expected-versus-found trait information. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Foo`, `Bar`; structs `Struct`; functions `foo`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `1` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `1` expected diagnostic annotation(s) mark the spans that must be rejected.

## Dependencies
- compile flags: `--error-format=human --color=always`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with error reporting for opaque return types, dyn compatibility, and expected-versus-found trait information.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around error reporting for opaque return types, dyn compatibility, and expected-versus-found trait information can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- Compiletest directives present: `//@ only-linux`, `//@ compile-flags: --error-format=human --color=always`.
- Expected diagnostics include: `? RAW the trait bound`.
- Local metrics: `21` line(s), `2` function(s), `2` trait(s), `0` impl block(s), and `0` macro definition(s).
