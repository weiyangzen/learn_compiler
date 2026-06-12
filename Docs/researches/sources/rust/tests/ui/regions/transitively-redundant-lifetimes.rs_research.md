# Research: sources/rust/tests/ui/regions/transitively-redundant-lifetimes.rs

## Purpose
This negative UI test exercises Rust compiler regions/lifetime checking behavior for `transitively redundant lifetimes`. It focuses on how explicit lifetimes, inferred regions, outlives bounds, trait objects, closures, and borrow scopes are accepted or rejected by type checking.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `a`, fn `b`, struct `Foo`, fn `c`, struct `Bar`, fn `d`, fn `ok`, trait `Tr`, fn `main`. Main semantic features: lifetime/region parameters, associated types/projections, array repeat expressions. The source is small and purpose-built: 20 physical lines, 13 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 5 inline diagnostic marker lines. Representative code fragments: `#![deny(redundant_lifetimes)]`; `fn a<'a, 'b>(x: &'a &'b &'a ()) {}`; `fn b<'a: 'b, 'b: 'a>() {}`; `struct Foo<T: 'static>(T);`; `fn c<'a>(_: Foo<&'a ()>) {}`; `struct Bar<'a>(&'a ());`.

## Control Flow
The file uses `main` as the primary test entry point. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/regions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/regions/transitively-redundant-lifetimes.rs`.

## Risks
Risk is concentrated in subtle lifetime generalization, variance, and outlives inference changes; a compiler refactor could accept an escaping borrow, reject a valid coercion, or shift diagnostics away from the annotated span. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #![deny(redundant_lifetimes)]. Expected diagnostics include: `ERROR unnecessary lifetime parameter 'b`; `ERROR unnecessary lifetime parameter 'a`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
