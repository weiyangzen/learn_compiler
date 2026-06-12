# Research: sources/rust/tests/ui/impl-trait/impl-trait-plus-priority.rs

## Purpose
This file is a diagnostic UI test Rust UI test for `impl Trait` behavior. It belongs to the ``impl Trait` behavior` cluster and exercises opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of type aliases `A`; functions `f`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `13` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `4` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `11` expected diagnostic annotation(s) mark the spans that must be rejected.

## Dependencies
- compile flags: `-Z parse-crate-root-only`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- Compiletest directives present: `//@ compile-flags: -Z parse-crate-root-only`.
- Expected diagnostics include: `ERROR ambiguous \`+\` in a type`; `ERROR expected a path on the left-hand side of \`+\``.
- Local metrics: `49` line(s), `2` function(s), `0` trait(s), `0` impl block(s), and `0` macro definition(s).
