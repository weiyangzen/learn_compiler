# Research: sources/rust/tests/ui/regions/regions-bounded-by-trait-requiring-static.rs

## Purpose
This negative UI test exercises Rust compiler regions/lifetime checking behavior for `regions bounded by trait requiring static`. It focuses on how explicit lifetimes, inferred regions, outlives bounds, trait objects, closures, and borrow scopes are accepted or rejected by type checking.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: trait `Dummy`, fn `assert_send`, fn `static_lifime_ok`, const/static `isize`, const/static `str`, const/static `mut`, fn `param_not_ok`, fn `param_not_ok1`, fn `param_not_ok2`, fn `box_ok`, fn `box_with_region_not_ok`, fn `unsafe_ok1`, fn `unsafe_ok2`, fn `unsafe_ok3`, fn `main`. Main semantic features: lifetime/region parameters, associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 69 physical lines, 52 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 6 inline diagnostic marker lines. Representative code fragments: `trait Dummy : 'static { }`; `fn assert_send<T:'static>() { }`; `fn static_lifime_ok<'a,T,U:Send>(_: &'a isize) {`; `assert_send::<&'static isize>();`; `assert_send::<&'static str>();`; `assert_send::<&'static [isize]>();`.

## Control Flow
The file uses `main` as the primary test entry point. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/regions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/regions/regions-bounded-by-trait-requiring-static.rs`.

## Risks
Risk is concentrated in subtle lifetime generalization, variance, and outlives inference changes; a compiler refactor could accept an escaping borrow, reject a valid coercion, or shift diagnostics away from the annotated span. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR lifetime may not live long enough`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
