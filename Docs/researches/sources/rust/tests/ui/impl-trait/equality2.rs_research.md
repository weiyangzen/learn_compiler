# Research: sources/rust/tests/ui/impl-trait/equality2.rs

## Purpose
This file is a diagnostic UI test Rust UI test for `impl Trait` behavior. It belongs to the ``impl Trait` behavior` cluster and exercises opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Foo`, `Leak`; type aliases `T`; functions `hide`, `leak`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `4` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![feature(specialization)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `12` expected diagnostic annotation(s) mark the spans that must be rejected.

## Dependencies
- unstable feature gates: `specialization`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- Compiletest directives present: `//@ dont-require-annotations: NOTE`.
- Expected diagnostics include: `ERROR mismatched types`; `NOTE expected type \`u32\``; `NOTE found opaque type \`impl Foo\``; `NOTE expected \`u32\`, found opaque type`; `NOTE expected type \`i32\``; `NOTE found associated type \`<impl Foo as Leak>::T\``; `NOTE expected \`i32\`, found associated type`; `NOTE expected \`u32\`, found \`i32\``.
- Local metrics: `46` line(s), `3` function(s), `2` trait(s), `0` impl block(s), and `0` macro definition(s).
