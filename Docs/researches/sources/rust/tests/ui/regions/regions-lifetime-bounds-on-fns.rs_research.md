# Research: sources/rust/tests/ui/regions/regions-lifetime-bounds-on-fns.rs

## Purpose
This negative UI test exercises Rust compiler regions/lifetime checking behavior for `regions lifetime bounds on fns`. It focuses on how explicit lifetimes, inferred regions, outlives bounds, trait objects, closures, and borrow scopes are accepted or rejected by type checking.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `a`, fn `b`, fn `c`, fn `d`, fn `e`, fn `main`. Main semantic features: lifetime/region parameters, associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 30 physical lines, 25 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 3 inline diagnostic marker lines. Representative code fragments: `fn a<'a, 'b:'a>(x: &mut &'a isize, y: &mut &'b isize) {`; `*x = *y;`; `}`; `fn b<'a, 'b>(x: &mut &'a isize, y: &mut &'b isize) {`; `*x = *y;`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/regions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/regions/regions-lifetime-bounds-on-fns.rs`.

## Risks
Risk is concentrated in subtle lifetime generalization, variance, and outlives inference changes; a compiler refactor could accept an escaping borrow, reject a valid coercion, or shift diagnostics away from the annotated span. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR: lifetime may not live long enough`; `ERROR mismatched types [E0308]`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
