# Research: sources/rust/tests/ui/resolve/privacy-enum-ctor.rs

## Purpose
This negative UI test covers Rust name resolution for `privacy enum ctor`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: enum `E`, enum `Z`, fn `f`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 72 physical lines, 67 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 23 inline diagnostic marker lines. Representative code fragments: `mod m {`; `pub enum E {`; `Fn(u8),`; `Struct {`; `s: u8,`; `},`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `mod m {`, `use crate::m::n::Z`, `use m::E`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/privacy-enum-ctor.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 12 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ edition:2015. Expected diagnostics include: `ERROR expected value, found enum n::Z`; `ERROR expected value, found enum Z`; `ERROR mismatched types`; `ERROR expected value, found struct variant Z::Struct`; `ERROR expected function, found enum variant Z::Unit`; `ERROR expected value, found enum m::E`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
