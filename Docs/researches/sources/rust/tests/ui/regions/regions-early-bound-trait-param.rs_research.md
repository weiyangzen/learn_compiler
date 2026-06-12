# Research: sources/rust/tests/ui/regions/regions-early-bound-trait-param.rs

## Purpose
This positive/auxiliary UI test exercises Rust compiler regions/lifetime checking behavior for `regions early bound trait param`. It focuses on how explicit lifetimes, inferred regions, outlives bounds, trait objects, closures, and borrow scopes are accepted or rejected by type checking.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: trait `Trait`, fn `long`, fn `short`, fn `poly_invoke`, fn `object_invoke1`, struct `Struct1`, fn `field_invoke1`, struct `Struct2`, fn `object_invoke2`, fn `field_invoke2`, trait `MakerTrait`, fn `mk`, fn `make_val`, trait `RefMakerTrait`, fn `make_ref`, enum `List`, fn `car`, fn `cdr`. Main semantic features: lifetime/region parameters, trait object or dyn coercion, associated types/projections, array repeat expressions, name resolution and imports, return expression behavior. The source is small and purpose-built: 132 physical lines, 112 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 0 inline diagnostic marker lines. Representative code fragments: `trait Trait<'a> {`; `fn long(&'a self) -> isize;`; `fn short<'b>(&'b self) -> isize;`; `}`; `fn poly_invoke<'c, T: Trait<'c>>(x: &'c T) -> (isize, isize) {`; `let l = x.long();`.

## Control Flow
The file uses `main` as the primary test entry point. A `match` expression drives branch-sensitive checking. Explicit `return` expressions are part of the diagnostic surface. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/regions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/regions/regions-early-bound-trait-param.rs`.

## Risks
Risk is concentrated in subtle lifetime generalization, variance, and outlives inference changes; a compiler refactor could accept an escaping borrow, reject a valid coercion, or shift diagnostics away from the annotated span. There are no inline expected-error annotations, so the main risk is unintended failure of a pass/build/auxiliary case.

## Test/Build Signals
Harness directives/attributes: @ run-pass. No `//~` diagnostic annotations appear, indicating a pass-style or auxiliary source unless external harness metadata says otherwise. Pass/build markers in the source are the strongest success signal.
