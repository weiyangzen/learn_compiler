# Research: sources/rust/tests/ui/resolve/export-fully-qualified-2018.rs

## Purpose
This negative UI test covers Rust name resolution for `export fully qualified 2018`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `bar`, fn `baz`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 14 physical lines, 10 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 2 inline diagnostic marker lines. Representative code fragments: `mod foo {`; `pub fn bar() { foo::baz(); }`; `fn baz() { }`; `}`; `fn main() { }`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `mod foo {`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/export-fully-qualified-2018.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ edition:2018. Expected diagnostics include: `ERROR: cannot find`; `NOTE: use of unresolved module or unlinked crate foo`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
