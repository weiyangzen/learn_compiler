# Research: sources/rust/tests/ui/regions/regions-outlives-projection-container.rs

## Purpose
This negative UI test exercises Rust compiler regions/lifetime checking behavior for `regions outlives projection container`. It focuses on how explicit lifetimes, inferred regions, outlives bounds, trait objects, closures, and borrow scopes are accepted or rejected by type checking.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: trait `TheTrait`, type `TheAssocType`, struct `TheType`, struct `WithAssoc`, struct `WithoutAssoc`, fn `with_assoc`, fn `with_assoc1`, fn `without_assoc`, fn `call_with_assoc`, fn `call_without_assoc`, fn `call`, fn `main`. Main semantic features: lifetime/region parameters, associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 77 physical lines, 59 nonblank lines, 2 attribute/directive-style Rust attribute lines, and 4 inline diagnostic marker lines. Representative code fragments: `#![allow(dead_code)]`; `#![feature(rustc_attrs)]`; `pub trait TheTrait {`; `type TheAssocType;`; `}`; `pub struct TheType<'b> {`.

## Control Flow
The file uses `main` as the primary test entry point. Looping code is present, so borrow scopes or name lookup are tested across repeated control-flow edges. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/regions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/regions/regions-outlives-projection-container.rs`.

## Risks
Risk is concentrated in subtle lifetime generalization, variance, and outlives inference changes; a compiler refactor could accept an escaping borrow, reject a valid coercion, or shift diagnostics away from the annotated span. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #![allow(dead_code)]; #![feature(rustc_attrs)]. Expected diagnostics include: `ERROR lifetime may not live long enough`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
