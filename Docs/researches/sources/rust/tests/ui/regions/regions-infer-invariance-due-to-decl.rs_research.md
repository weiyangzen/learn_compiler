# Research: sources/rust/tests/ui/regions/regions-infer-invariance-due-to-decl.rs

## Purpose
This negative UI test exercises Rust compiler regions/lifetime checking behavior for `regions infer invariance due to decl`. It focuses on how explicit lifetimes, inferred regions, outlives bounds, trait objects, closures, and borrow scopes are accepted or rejected by type checking.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `Invariant`, fn `to_same_lifetime`, fn `to_longer_lifetime`, fn `main`. Main semantic features: lifetime/region parameters, associated types/projections, name resolution and imports. The source is small and purpose-built: 17 physical lines, 13 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `use std::marker;`; `struct Invariant<'a> {`; `marker: marker::PhantomData<*mut &'a()>`; `}`; `fn to_same_lifetime<'r>(b_isize: Invariant<'r>) {`; `let bj: Invariant<'r> = b_isize;`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `use std::marker`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/regions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/regions/regions-infer-invariance-due-to-decl.rs`.

## Risks
Risk is concentrated in subtle lifetime generalization, variance, and outlives inference changes; a compiler refactor could accept an escaping borrow, reject a valid coercion, or shift diagnostics away from the annotated span. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR lifetime may not live long enough`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
