# Research: sources/rust/tests/ui/regions/regions-free-region-outlives-static-outlives-free-region.rs

## Purpose
This negative UI test exercises Rust compiler regions/lifetime checking behavior for `regions free region outlives static outlives free region`. It focuses on how explicit lifetimes, inferred regions, outlives bounds, trait objects, closures, and borrow scopes are accepted or rejected by type checking.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `test`, fn `main`. Main semantic features: lifetime/region parameters, associated types/projections, array repeat expressions. The source is small and purpose-built: 19 physical lines, 16 nonblank lines, 2 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `#![allow(dead_code)]`; `#![warn(redundant_lifetimes)]`; `fn test<'a,'b>(x: &'a i32) -> &'b i32`; `where 'a: 'static`; `{`; `x`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/regions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/regions/regions-free-region-outlives-static-outlives-free-region.rs`.

## Risks
Risk is concentrated in subtle lifetime generalization, variance, and outlives inference changes; a compiler refactor could accept an escaping borrow, reject a valid coercion, or shift diagnostics away from the annotated span. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ run-pass; #![allow(dead_code)]; #![warn(redundant_lifetimes)]. Expected diagnostics include: `WARN unnecessary lifetime parameter 'a`. Pass/build markers in the source are the strongest success signal.
