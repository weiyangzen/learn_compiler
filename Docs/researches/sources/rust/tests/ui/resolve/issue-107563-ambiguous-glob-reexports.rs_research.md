# Research: sources/rust/tests/ui/resolve/issue-107563-ambiguous-glob-reexports.rs

## Purpose
This negative UI test covers Rust name resolution for `issue 107563 ambiguous glob reexports`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: type `X`, type `Y`, type `A`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 34 physical lines, 27 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 3 inline diagnostic marker lines. Representative code fragments: `#![deny(ambiguous_glob_reexports)]`; `pub mod foo {`; `pub type X = u8;`; `}`; `pub mod bar {`; `pub type X = u8;`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `mod ambiguous {`, `mod m1 { pub type A = u8; }`, `mod m2 { pub type A = u8; }`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/issue-107563-ambiguous-glob-reexports.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ edition:2015; #![deny(ambiguous_glob_reexports)]. Expected diagnostics include: `ERROR ambiguous glob re-exports`; `ERROR A is ambiguous`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
