# Research: sources/rust/tests/ui/regions/regions-static-bound-rpass.rs

## Purpose
This negative UI test exercises Rust compiler regions/lifetime checking behavior for `regions static bound rpass`. It focuses on how explicit lifetimes, inferred regions, outlives bounds, trait objects, closures, and borrow scopes are accepted or rejected by type checking.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `invariant_id`, fn `static_id`, fn `static_id_indirect`, fn `ref_id`, const/static `UNIT`, fn `main`. Main semantic features: lifetime/region parameters, associated types/projections, array repeat expressions. The source is small and purpose-built: 29 physical lines, 22 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 4 inline diagnostic marker lines. Representative code fragments: `#![warn(redundant_lifetimes)]`; `fn invariant_id<'a,'b>(t: &'b mut &'static ()) -> &'b mut &'a ()`; `where 'a: 'static { t }`; `fn static_id<'a>(t: &'a ()) -> &'static ()`; `where 'a: 'static { t }`; `fn static_id_indirect<'a,'b>(t: &'a ()) -> &'static ()`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/regions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/regions/regions-static-bound-rpass.rs`.

## Risks
Risk is concentrated in subtle lifetime generalization, variance, and outlives inference changes; a compiler refactor could accept an escaping borrow, reject a valid coercion, or shift diagnostics away from the annotated span. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ run-pass; #![warn(redundant_lifetimes)]. Expected diagnostics include: `WARN unnecessary lifetime parameter 'a`; `WARN unnecessary lifetime parameter 'b`. Pass/build markers in the source are the strongest success signal.
