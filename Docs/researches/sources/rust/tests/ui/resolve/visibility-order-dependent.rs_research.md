# Research: sources/rust/tests/ui/resolve/visibility-order-dependent.rs

## Purpose
This negative UI test covers Rust name resolution for `visibility order dependent`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `Foo`, struct `Bar`, fn `main`. Main semantic features: associated types/projections, name resolution and imports. The source is small and purpose-built: 14 physical lines, 11 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 2 inline diagnostic marker lines. Representative code fragments: `mod foo {`; `pub(in crate::bar) struct Foo;`; `}`; `mod bar {`; `pub(in crate::foo) struct Bar;`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `mod foo {`, `mod bar {`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/visibility-order-dependent.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ edition: 2021. Expected diagnostics include: `ERROR visibilities can only be restricted to ancestor modules`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
