# Research: sources/rust/tests/ui/regions/regions-infer-paramd-indirect.rs

## Purpose
This negative UI test exercises Rust compiler regions/lifetime checking behavior for `regions infer paramd indirect`. It focuses on how explicit lifetimes, inferred regions, outlives bounds, trait objects, closures, and borrow scopes are accepted or rejected by type checking.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: type `A`, type `B`, struct `C`, trait `SetF`, fn `set_f_ok`, fn `set_f_bad`, fn `main`. Main semantic features: lifetime/region parameters, associated types/projections, name resolution and imports. The source is small and purpose-built: 27 physical lines, 21 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `type A<'a> = &'a isize;`; `type B<'a> = Box<A<'a>>;`; `struct C<'a> {`; `f: Box<B<'a>>`; `}`; `trait SetF<'a> {`.

## Control Flow
The file uses `main` as the primary test entry point. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/regions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/regions/regions-infer-paramd-indirect.rs`.

## Risks
Risk is concentrated in subtle lifetime generalization, variance, and outlives inference changes; a compiler refactor could accept an escaping borrow, reject a valid coercion, or shift diagnostics away from the annotated span. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR lifetime may not live long enough`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
