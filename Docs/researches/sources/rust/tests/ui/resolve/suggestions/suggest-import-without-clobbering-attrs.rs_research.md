# Research: sources/rust/tests/ui/resolve/suggestions/suggest-import-without-clobbering-attrs.rs

## Purpose
This negative UI test covers Rust name resolution for `suggest import without clobbering attrs`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `z`, struct `Whatever`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 16 physical lines, 13 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `#[cfg(true)]`; `use y::Whatever;`; `mod y {`; `pub(crate) fn z() {}`; `pub(crate) struct Whatever;`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `use y::Whatever`, `mod y {`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve/suggestions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/suggestions/suggest-import-without-clobbering-attrs.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ edition:2015; @ run-rustfix; @ compile-flags: -Aunused. Expected diagnostics include: `ERROR cannot find function z in this scope`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
