# Research: sources/rust/tests/ui/resolve/decl-macro-use-no-ice.rs

## Purpose
This negative UI test covers Rust name resolution for `decl macro use no ice`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 20 physical lines, 15 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `#![feature(decl_macro)]`; `mod foo {`; `macro f() {}`; `pub macro m() {`; `use f;`; `f!();`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `mod foo {`, `use f`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/decl-macro-use-no-ice.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ edition: 2024; #![feature(decl_macro)]. Expected diagnostics include: `ERROR f is private, and cannot be re-exported`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
