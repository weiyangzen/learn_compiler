# Research: sources/rust/tests/ui/resolve/dont-compute-arg-names-for-non-fn.rs

## Purpose
This negative UI test covers Rust name resolution for `dont compute arg names for non fn`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `main`. Main semantic features: associated types/projections, name resolution and imports. The source is small and purpose-built: 11 physical lines, 7 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `extern crate foreign_trait_with_assoc;`; `use foreign_trait_with_assoc::Foo;`; `impl Foo for Bar {}`; `fn main() {}`.

## Control Flow
The file uses `main` as the primary test entry point. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `@ aux-build:foreign-trait-with-assoc.rs`, `extern crate foreign_trait_with_assoc`, `use foreign_trait_with_assoc::Foo`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/dont-compute-arg-names-for-non-fn.rs`. Its `aux-build` directive links it to a companion crate during the test build.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ aux-build:foreign-trait-with-assoc.rs. Expected diagnostics include: `ERROR cannot find type Bar in this scope`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
