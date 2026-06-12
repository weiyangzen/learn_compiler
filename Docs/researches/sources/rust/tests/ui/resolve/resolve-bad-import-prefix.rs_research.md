# Research: sources/rust/tests/ui/resolve/resolve-bad-import-prefix.rs

## Purpose
This negative UI test covers Rust name resolution for `resolve bad import prefix`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: enum `E`, struct `S`, trait `Tr`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 15 physical lines, 13 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 2 inline diagnostic marker lines. Representative code fragments: `mod m {}`; `enum E {}`; `struct S;`; `trait Tr {}`; `use {};`; `use ::{};`.

## Control Flow
The file uses `main` as the primary test entry point. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `mod m {}`, `use {}`, `use ::{}`, `use m::{}`, `use E::{}`, `use S::{}`, `use Tr::{}`, `use Nonexistent::{}`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/resolve-bad-import-prefix.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ edition:2015. Expected diagnostics include: `ERROR unresolved import S`; `ERROR unresolved import Nonexistent`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
