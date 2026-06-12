# Research: sources/rust/tests/ui/resolve/underscore-bindings-disambiguators.rs

## Purpose
This negative UI test covers Rust name resolution for `underscore bindings disambiguators`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: macro `impl_for_transmute_from`, const/static `_`. Main semantic features: lifetime/region parameters, associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 28 physical lines, 23 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 8 inline diagnostic marker lines. Representative code fragments: `#![crate_type = "lib"]`; `macro_rules! impl_for_transmute_from {`; `() => {`; `const _: () = {};`; `};`; `}`.

## Control Flow
Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `mod impls {`, `use super::*`, `use X as Y`, `use Z as W`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/underscore-bindings-disambiguators.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ edition:2015. Expected diagnostics include: `ERROR: evaluation panicked`; `ERROR: unresolved import`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
