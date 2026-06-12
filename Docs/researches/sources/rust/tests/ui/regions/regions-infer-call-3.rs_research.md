# Research: sources/rust/tests/ui/regions/regions-infer-call-3.rs

## Purpose
This negative UI test exercises Rust compiler regions/lifetime checking behavior for `regions infer call 3`. It focuses on how explicit lifetimes, inferred regions, outlives bounds, trait objects, closures, and borrow scopes are accepted or rejected by type checking.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `select`, fn `with`, fn `manip`, fn `main`. Main semantic features: lifetime/region parameters, associated types/projections. The source is small and purpose-built: 14 physical lines, 11 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `fn select<'r>(x: &'r isize, y: &'r isize) -> &'r isize { x }`; `fn with<T, F>(f: F) -> T where F: FnOnce(&isize) -> T {`; `f(&20)`; `}`; `fn manip<'a>(x: &'a isize) -> isize {`; `let z = with(|y| { select(x, y) });`.

## Control Flow
The file uses `main` as the primary test entry point. Closure syntax appears, making capture and inferred closure signature behavior relevant. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/regions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/regions/regions-infer-call-3.rs`.

## Risks
Risk is concentrated in subtle lifetime generalization, variance, and outlives inference changes; a compiler refactor could accept an escaping borrow, reject a valid coercion, or shift diagnostics away from the annotated span. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR lifetime may not live long enough`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
