# Research: sources/rust/tests/ui/regions/regions-name-undeclared.rs

## Purpose
This negative UI test exercises Rust compiler regions/lifetime checking behavior for `regions name undeclared`. It focuses on how explicit lifetimes, inferred regions, outlives bounds, trait objects, closures, and borrow scopes are accepted or rejected by type checking.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `Foo`, fn `m1`, fn `m2`, fn `m3`, fn `m4`, fn `m5`, fn `m6`, fn `bar`, type `X`, enum `E`, struct `S`, fn `f`, fn `g`, fn `h`, fn `fn_types`, struct `Bug`, fn `buggy`, fn `main`. Main semantic features: lifetime/region parameters, trait object or dyn coercion, higher-ranked bounds, associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 58 physical lines, 49 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 12 inline diagnostic marker lines. Representative code fragments: `struct Foo<'a> {`; `x: &'a isize`; `}`; `impl<'a> Foo<'a> {`; `fn m1(&self, arg: &'a isize) { }`; `fn m2(&'a self) { }`.

## Control Flow
The file uses `main` as the primary test entry point. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/regions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/regions/regions-name-undeclared.rs`.

## Risks
Risk is concentrated in subtle lifetime generalization, variance, and outlives inference changes; a compiler refactor could accept an escaping borrow, reject a valid coercion, or shift diagnostics away from the annotated span. The file has 3 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ edition:2018. Expected diagnostics include: `ERROR undeclared lifetime`; `ERROR can't use generic parameters from outer item`; `ERROR use of undeclared lifetime name 'a`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
