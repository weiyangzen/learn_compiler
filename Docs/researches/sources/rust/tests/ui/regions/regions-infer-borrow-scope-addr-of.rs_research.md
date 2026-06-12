# Research: sources/rust/tests/ui/regions/regions-infer-borrow-scope-addr-of.rs

## Purpose
This positive/auxiliary UI test exercises Rust compiler regions/lifetime checking behavior for `regions infer borrow scope addr of`. It focuses on how explicit lifetimes, inferred regions, outlives bounds, trait objects, closures, and borrow scopes are accepted or rejected by type checking.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `main`. Main semantic features: associated types/projections, name resolution and imports. The source is small and purpose-built: 23 physical lines, 20 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 0 inline diagnostic marker lines. Representative code fragments: `use std::mem::swap;`; `pub fn main() {`; `let mut x = 4;`; `for i in 0_usize..3 {`; `match i {`; `i => {`.

## Control Flow
The file uses `main` as the primary test entry point. A `match` expression drives branch-sensitive checking. Looping code is present, so borrow scopes or name lookup are tested across repeated control-flow edges. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `use std::mem::swap`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/regions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/regions/regions-infer-borrow-scope-addr-of.rs`.

## Risks
Risk is concentrated in subtle lifetime generalization, variance, and outlives inference changes; a compiler refactor could accept an escaping borrow, reject a valid coercion, or shift diagnostics away from the annotated span. There are no inline expected-error annotations, so the main risk is unintended failure of a pass/build/auxiliary case.

## Test/Build Signals
Harness directives/attributes: @ run-pass. No `//~` diagnostic annotations appear, indicating a pass-style or auxiliary source unless external harness metadata says otherwise. Pass/build markers in the source are the strongest success signal.
