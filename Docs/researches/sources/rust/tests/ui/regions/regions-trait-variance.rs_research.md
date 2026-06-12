# Research: sources/rust/tests/ui/regions/regions-trait-variance.rs

## Purpose
This negative UI test exercises Rust compiler regions/lifetime checking behavior for `regions trait variance`. It focuses on how explicit lifetimes, inferred regions, outlives bounds, trait objects, closures, and borrow scopes are accepted or rejected by type checking.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: trait `X`, fn `get_i`, struct `B`, fn `drop`, struct `A`, fn `make_a`, fn `make_make_a`, fn `main`. Main semantic features: lifetime/region parameters, trait object or dyn coercion, associated types/projections, name resolution and imports, return expression behavior. The source is small and purpose-built: 44 physical lines, 34 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `trait X {`; `fn get_i(&self) -> isize;`; `}`; `struct B {`; `i: isize`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. Explicit `return` expressions are part of the diagnostic surface. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/regions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/regions/regions-trait-variance.rs`.

## Risks
Risk is concentrated in subtle lifetime generalization, variance, and outlives inference changes; a compiler refactor could accept an escaping borrow, reject a valid coercion, or shift diagnostics away from the annotated span. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR cannot return value referencing local data *b`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
