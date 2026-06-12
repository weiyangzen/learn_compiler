# Research: sources/rust/tests/ui/resolve/ice-on-shadowing-std-with-attr.rs

## Purpose
This negative UI test covers Rust name resolution for `ice on shadowing std with attr`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: no named top-level API; the test is expressed through local items, expressions, attributes, or intentionally unresolved names. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 14 physical lines, 11 nonblank lines, 2 attribute/directive-style Rust attribute lines, and 4 inline diagnostic marker lines. Representative code fragments: `#![crate_type = "lib"]`; `#[foobar]`; `extern crate core as std;`; `mod inner {`; `use std::collections::hash_map::HashMap;`; `use std::vec::IntoIter;`.

## Control Flow
The test is mostly declaration-oriented; compiler behavior is triggered by parsing, type checking, resolving, or validating item definitions rather than by runtime execution.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `extern crate core as std`, `mod inner {`, `use std::collections::hash_map::HashMap`, `use std::vec::IntoIter`, `use crate::*`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/ice-on-shadowing-std-with-attr.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 4 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ edition: 2024. Expected diagnostics include: `ERROR cannot find attribute foobar in this scope`; `ERROR macro-expanded extern crate items cannot shadow names passed with --extern`; `ERROR cannot find collections in std`; `ERROR unresolved import std::vec`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
