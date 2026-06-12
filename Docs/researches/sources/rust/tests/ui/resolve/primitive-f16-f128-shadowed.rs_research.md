# Research: sources/rust/tests/ui/resolve/primitive-f16-f128-shadowed.rs

## Purpose
This positive/auxiliary UI test covers Rust name resolution for `primitive f16 f128 shadowed`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `f16`, struct `f128`, trait `SealedHalf`, trait `SealedQuad`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 34 physical lines, 26 nonblank lines, 2 attribute/directive-style Rust attribute lines, and 0 inline diagnostic marker lines. Representative code fragments: `mod binary16 {`; `#[allow(non_camel_case_types)]`; `pub struct f16(u16);`; `}`; `mod binary128 {`; `#[allow(non_camel_case_types)]`.

## Control Flow
One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `mod binary16 {`, `mod binary128 {`, `mod private16 {`, `use crate::f16`, `mod private128 {`, `use crate::f128`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/primitive-f16-f128-shadowed.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. There are no inline expected-error annotations, so the main risk is unintended failure of a pass/build/auxiliary case.

## Test/Build Signals
Harness directives/attributes: @ compile-flags: --crate-type=lib; @ check-pass; @ revisions: e2015 e2018; @[e2018] edition:2018; #[allow(non_camel_case_types)]. No `//~` diagnostic annotations appear, indicating a pass-style or auxiliary source unless external harness metadata says otherwise. Pass/build markers in the source are the strongest success signal.
