# Research: sources/rust/tests/ui/resolve/hidden_glob_reexports.rs

## Purpose
This negative UI test covers Rust name resolution for `hidden glob reexports`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `Foo`, struct `Bar`, struct `Qux`, struct `u8`, struct `World`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 52 physical lines, 40 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 3 inline diagnostic marker lines. Representative code fragments: `pub mod upstream_a {`; `mod inner {`; `pub struct Foo {}`; `pub struct Bar {}`; `}`; `struct Foo;`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `mod inner {`, `mod other {`, `use self::other::Foo`, `mod no_def_id {`, `use std::primitive::u8`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/hidden_glob_reexports.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ check-pass; #![allow(non_camel_case_types)]. Expected diagnostics include: `WARN private item shadows public glob re-export`. Pass/build markers in the source are the strongest success signal.
