# Research: sources/rust/tests/ui/resolve/primitive-f16-f128-shadowed-mod.rs

## Purpose
This positive/auxiliary UI test covers Rust name resolution for `primitive f16 f128 shadowed mod`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `a16`, fn `a128`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 19 physical lines, 15 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 0 inline diagnostic marker lines. Representative code fragments: `mod f16 {`; `pub fn a16() {}`; `}`; `mod f128 {`; `pub fn a128() {}`; `}`.

## Control Flow
Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `mod f16 {`, `mod f128 {`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/primitive-f16-f128-shadowed-mod.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. There are no inline expected-error annotations, so the main risk is unintended failure of a pass/build/auxiliary case.

## Test/Build Signals
Harness directives/attributes: @ compile-flags: --crate-type=lib; @ check-pass; @ revisions: e2015 e2018; @[e2018] edition:2018. No `//~` diagnostic annotations appear, indicating a pass-style or auxiliary source unless external harness metadata says otherwise. Pass/build markers in the source are the strongest success signal.
