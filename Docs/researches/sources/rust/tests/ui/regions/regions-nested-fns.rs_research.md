# Research: sources/rust/tests/ui/regions/regions-nested-fns.rs

## Purpose
This negative UI test exercises Rust compiler regions/lifetime checking behavior for `regions nested fns`. It focuses on how explicit lifetimes, inferred regions, outlives bounds, trait objects, closures, and borrow scopes are accepted or rejected by type checking.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `ignore`, fn `nested`, fn `main`. Main semantic features: lifetime/region parameters, trait object or dyn coercion, higher-ranked bounds, associated types/projections, array repeat expressions, name resolution and imports, return expression behavior. The source is small and purpose-built: 24 physical lines, 20 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 4 inline diagnostic marker lines. Representative code fragments: `fn ignore<T>(t: T) {}`; `fn nested<'x>(x: &'x isize) {`; `let y = 3;`; `let mut ay = &y;`; `ignore::<Box<dyn for<'z> FnMut(&'z isize)>>(Box::new(|z| {`; `ay = x;`.

## Control Flow
The file uses `main` as the primary test entry point. Explicit `return` expressions are part of the diagnostic surface. Closure syntax appears, making capture and inferred closure signature behavior relevant. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/regions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/regions/regions-nested-fns.rs`.

## Risks
Risk is concentrated in subtle lifetime generalization, variance, and outlives inference changes; a compiler refactor could accept an escaping borrow, reject a valid coercion, or shift diagnostics away from the annotated span. The file has 4 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR y does not live long enough [E0597]`; `ERROR y does not live long enough`; `ERROR borrowed data escapes outside of closure [E0521]`; `ERROR lifetime may not live long enough`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
