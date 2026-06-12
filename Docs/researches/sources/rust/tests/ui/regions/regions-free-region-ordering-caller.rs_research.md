# Research: sources/rust/tests/ui/regions/regions-free-region-ordering-caller.rs

## Purpose
This negative UI test exercises Rust compiler regions/lifetime checking behavior for `regions free region ordering caller`. It focuses on how explicit lifetimes, inferred regions, outlives bounds, trait objects, closures, and borrow scopes are accepted or rejected by type checking.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `Paramd`, fn `call2`, fn `call3`, fn `call4`, fn `main`. Main semantic features: lifetime/region parameters, associated types/projections. The source is small and purpose-built: 23 physical lines, 18 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 3 inline diagnostic marker lines. Representative code fragments: `struct Paramd<'a> { x: &'a usize }`; `fn call2<'a, 'b>(a: &'a usize, b: &'b usize) {`; `let z: Option<&'b &'a usize> = None;`; `}`; `fn call3<'a, 'b>(a: &'a usize, b: &'b usize) {`; `let y: Paramd<'a> = Paramd { x: a };`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/regions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/regions/regions-free-region-ordering-caller.rs`.

## Risks
Risk is concentrated in subtle lifetime generalization, variance, and outlives inference changes; a compiler refactor could accept an escaping borrow, reject a valid coercion, or shift diagnostics away from the annotated span. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR lifetime may not live long enough`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
