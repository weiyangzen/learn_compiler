# Research: sources/rust/tests/ui/impl-trait/auto-trait-leakage/auto-trait-leak.rs

## Purpose
Cycles should work as the deferred obligations are independently resolved and only require the concrete return type, which can't depend on the obligation. It belongs to the `opaque auto-trait leakage` cluster and exercises auto-trait inference, coherence, and hidden-type leakage through `impl Trait`. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of functions `send`, `main`, `cycle1`, `cycle2`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `2` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.

## Dependencies
- notable `use` paths include `std::cell::Cell`, `std::rc::Rc`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with auto-trait inference, coherence, and hidden-type leakage through `impl Trait`.

## Risks
- Compiler changes around auto-trait inference, coherence, and hidden-type leakage through `impl Trait` can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- Compiletest directives present: `//@ ignore-parallel-frontend query cycle`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `21` line(s), `4` function(s), `0` trait(s), `0` impl block(s), and `0` macro definition(s).
