# Research: sources/rust/tests/ui/regions/regions-no-variance-from-fn-generics.rs

## Purpose
This positive/auxiliary UI test exercises Rust compiler regions/lifetime checking behavior for `regions no variance from fn generics`. It focuses on how explicit lifetimes, inferred regions, outlives bounds, trait objects, closures, and borrow scopes are accepted or rejected by type checking.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: trait `HasLife`, fn `dummy`, trait `UseLife01`, fn `refs`, trait `UseLife02`, trait `HasType`, trait `UseLife03`, fn `top_refs_1`, fn `top_refs_2`, fn `main`. Main semantic features: lifetime/region parameters, associated types/projections, array repeat expressions. The source is small and purpose-built: 44 physical lines, 31 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 0 inline diagnostic marker lines. Representative code fragments: `#![allow(unused_variables)]`; `pub trait HasLife<'a> {`; `fn dummy(&'a self) { }`; `}`; `trait UseLife01 {`; `fn refs<'a, H: HasLife<'a>>(&'a self) -> H;`.

## Control Flow
The file uses `main` as the primary test entry point. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/regions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/regions/regions-no-variance-from-fn-generics.rs`.

## Risks
Risk is concentrated in subtle lifetime generalization, variance, and outlives inference changes; a compiler refactor could accept an escaping borrow, reject a valid coercion, or shift diagnostics away from the annotated span. There are no inline expected-error annotations, so the main risk is unintended failure of a pass/build/auxiliary case.

## Test/Build Signals
Harness directives/attributes: @ check-pass; #![allow(unused_variables)]. No `//~` diagnostic annotations appear, indicating a pass-style or auxiliary source unless external harness metadata says otherwise. Pass/build markers in the source are the strongest success signal.
