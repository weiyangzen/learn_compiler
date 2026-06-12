# Research: sources/rust/tests/ui/resolve/editions-crate-root-2018.rs

## Purpose
This negative UI test covers Rust name resolution for `editions crate root 2018`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `global_inner`, fn `crate_inner`, fn `bare_global`, fn `bare_crate`, fn `main`. Main semantic features: associated types/projections, name resolution and imports. The source is small and purpose-built: 21 physical lines, 17 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 4 inline diagnostic marker lines. Representative code fragments: `mod inner {`; `fn global_inner(_: ::nonexistant::Foo) {`; `}`; `fn crate_inner(_: crate::nonexistant::Foo) {`; `}`; `fn bare_global(_: ::nonexistant) {`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `mod inner {`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/editions-crate-root-2018.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 3 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ edition:2018. Expected diagnostics include: `ERROR: cannot find nonexistant`; `ERROR: cannot find crate nonexistant`; `ERROR: cannot find type nonexistant in the crate root`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
