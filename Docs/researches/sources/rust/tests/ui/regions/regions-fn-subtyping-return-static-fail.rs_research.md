# Research: sources/rust/tests/ui/regions/regions-fn-subtyping-return-static-fail.rs

## Purpose
This negative UI test exercises Rust compiler regions/lifetime checking behavior for `regions fn subtyping return static fail`. It focuses on how explicit lifetimes, inferred regions, outlives bounds, trait objects, closures, and borrow scopes are accepted or rejected by type checking.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `S`, type `F`, fn `want_F`, type `G`, const/static `S`, fn `want_G`, fn `foo`, fn `bar`, fn `baz`, fn `supply_F`, fn `supply_G`, fn `main`. Main semantic features: lifetime/region parameters, higher-ranked bounds, associated types/projections, array repeat expressions, name resolution and imports, return expression behavior. The source is small and purpose-built: 51 physical lines, 39 nonblank lines, 2 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `#![allow(dead_code)]`; `#![allow(unused_variables)]`; `struct S;`; `type F = for<'cx> fn(&'cx S) -> &'cx S;`; `fn want_F(f: F) {}`; `type G = for<'cx> fn(&'cx S) -> &'static S;`.

## Control Flow
The file uses `main` as the primary test entry point. Explicit `return` expressions are part of the diagnostic surface. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/regions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/regions/regions-fn-subtyping-return-static-fail.rs`.

## Risks
Risk is concentrated in subtle lifetime generalization, variance, and outlives inference changes; a compiler refactor could accept an escaping borrow, reject a valid coercion, or shift diagnostics away from the annotated span. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #![allow(dead_code)]; #![allow(unused_variables)]. Expected diagnostics include: `ERROR mismatched types`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
