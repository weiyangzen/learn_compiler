# Research: sources/rust/tests/ui/resolve/unused-qualifications-suggestion.rs

## Purpose
This negative UI test covers Rust name resolution for `unused qualifications suggestion`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `bar`, fn `quux`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 25 physical lines, 20 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 2 inline diagnostic marker lines. Representative code fragments: `#![deny(unused_qualifications)]`; `mod foo {`; `pub fn bar() {}`; `}`; `mod baz {`; `pub mod qux {`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `mod foo {`, `mod baz {`, `use foo::bar`, `use baz::qux::quux`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/unused-qualifications-suggestion.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ run-rustfix; #![deny(unused_qualifications)]. Expected diagnostics include: `ERROR unnecessary qualification`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
