# Research: sources/rust/tests/ui/regions/regions-infer-call-2.rs

## Purpose
This positive/auxiliary UI test exercises Rust compiler regions/lifetime checking behavior for `regions infer call 2`. It focuses on how explicit lifetimes, inferred regions, outlives bounds, trait objects, closures, and borrow scopes are accepted or rejected by type checking.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `takes_two`, fn `with`, fn `has_one`, fn `main`. Main semantic features: lifetime/region parameters, associated types/projections. The source is small and purpose-built: 15 physical lines, 11 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 0 inline diagnostic marker lines. Representative code fragments: `fn takes_two(x: &isize, y: &isize) -> isize { *x + *y }`; `fn with<T, F>(f: F) -> T where F: FnOnce(&isize) -> T {`; `f(&20)`; `}`; `fn has_one<'a>(x: &'a isize) -> isize {`; `with(|y| takes_two(x, y))`.

## Control Flow
The file uses `main` as the primary test entry point. Closure syntax appears, making capture and inferred closure signature behavior relevant. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/regions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/regions/regions-infer-call-2.rs`.

## Risks
Risk is concentrated in subtle lifetime generalization, variance, and outlives inference changes; a compiler refactor could accept an escaping borrow, reject a valid coercion, or shift diagnostics away from the annotated span. There are no inline expected-error annotations, so the main risk is unintended failure of a pass/build/auxiliary case.

## Test/Build Signals
Harness directives/attributes: @ run-pass. No `//~` diagnostic annotations appear, indicating a pass-style or auxiliary source unless external harness metadata says otherwise. Pass/build markers in the source are the strongest success signal.
