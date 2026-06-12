# Research: sources/rust/tests/ui/regions/regions-static-bound.rs

## Purpose
This negative UI test exercises Rust compiler regions/lifetime checking behavior for `regions static bound`. It focuses on how explicit lifetimes, inferred regions, outlives bounds, trait objects, closures, and borrow scopes are accepted or rejected by type checking.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `static_id`, fn `static_id_indirect`, fn `static_id_wrong_way`, fn `error`, fn `main`. Main semantic features: lifetime/region parameters, associated types/projections, array repeat expressions. The source is small and purpose-built: 24 physical lines, 19 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 7 inline diagnostic marker lines. Representative code fragments: `#![warn(unused_lifetimes, redundant_lifetimes)]`; `fn static_id<'a,'b>(t: &'a ()) -> &'static () where 'a: 'static { t }`; `fn static_id_indirect<'a,'b>(t: &'a ()) -> &'static ()`; `where 'a: 'b, 'b: 'static { t }`; `fn static_id_wrong_way<'a>(t: &'a ()) -> &'static () where 'static: 'a {`; `t`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/regions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/regions/regions-static-bound.rs`.

## Risks
Risk is concentrated in subtle lifetime generalization, variance, and outlives inference changes; a compiler refactor could accept an escaping borrow, reject a valid coercion, or shift diagnostics away from the annotated span. The file has 5 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #![warn(unused_lifetimes, redundant_lifetimes)]. Expected diagnostics include: `WARN unnecessary lifetime parameter 'a`; `WARN lifetime parameter 'b never used`; `WARN unnecessary lifetime parameter 'b`; `ERROR lifetime may not live long enough`; `ERROR borrowed data escapes outside of function [E0521]`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
