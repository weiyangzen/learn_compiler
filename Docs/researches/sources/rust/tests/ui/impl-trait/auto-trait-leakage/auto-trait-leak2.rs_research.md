# Research: sources/rust/tests/ui/impl-trait/auto-trait-leakage/auto-trait-leak2.rs

## Purpose
Fast path, main can see the concrete type returned. It belongs to the `opaque auto-trait leakage` cluster and exercises auto-trait inference, coherence, and hidden-type leakage through `impl Trait`. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of functions `before`, `send`, `main`, `after`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `5` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `2` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `16` expected diagnostic annotation(s) mark the spans that must be rejected.

## Dependencies
- notable `use` paths include `std::cell::Cell`, `std::rc::Rc`
- compile flags: `-Zwrite-long-types-to-disk=yes`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with auto-trait inference, coherence, and hidden-type leakage through `impl Trait`.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around auto-trait inference, coherence, and hidden-type leakage through `impl Trait` can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- Compiletest directives present: `//@ compile-flags: -Zwrite-long-types-to-disk=yes`.
- Expected diagnostics include: `NOTE within this \`impl Fn`; `NOTE within the type \`impl Fn`; `NOTE expansion of desugaring`; `NOTE required by a bound`; `NOTE required by this bound`; `ERROR \`Rc<Cell<i32>>\` cannot be sent between threads safely`; `NOTE \`Rc<Cell<i32>>\` cannot be sent between threads safely`; `NOTE within this \`impl Fn(i32)\``.
- Local metrics: `40` line(s), `4` function(s), `0` trait(s), `0` impl block(s), and `0` macro definition(s).
