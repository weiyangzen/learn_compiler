# Research: sources/rust/tests/ui/impl-trait/dyn-trait-return-should-be-impl-trait.rs

## Purpose
[edition2015]~^ ERROR E0277 [edition2015]~| ERROR E0277 [edition2015]~| ERROR E0308 [edition2021]~^^^^ ERROR expected a type, found a trait. It belongs to the ``impl Trait` behavior` cluster and exercises opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Trait`; structs `Struct`; functions `fuz`, `bar`, `bap`, `ban`, `bak`, `bal`, `bax`, `bam`, `baq`, `baz`, `baw`, `bat`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `3` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![allow(bare_trait_objects)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `4` expected diagnostic annotation(s) mark the spans that must be rejected.

## Dependencies
- self-contained Rust source using the standard prelude and compiletest harness only

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- Compiletest directives present: `//@revisions: edition2015 edition2021`, `//@[edition2015] edition:2015`, `//@[edition2021] edition:2021`.
- Expected diagnostics include: `ERROR E0277`; `ERROR E0308`; `ERROR E0746`.
- Local metrics: `81` line(s), `14` function(s), `1` trait(s), `0` impl block(s), and `0` macro definition(s).
