# Research: sources/rust/tests/ui/resolve/issue-112472-multi-generics-suggestion.rs

## Purpose
This negative UI test covers Rust name resolution for `issue 112472 multi generics suggestion`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `Codec`, enum `ParseError`, fn `main`. Main semantic features: lifetime/region parameters, associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 31 physical lines, 25 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 4 inline diagnostic marker lines. Representative code fragments: `use std::fmt::Debug;`; `use std::marker::PhantomData;`; `use std::convert::{self, TryFrom};`; `#[allow(unused)]`; `struct Codec<EncodeLine, DecodeLine> {`; `phantom_decode: PhantomData<DecodeLine>,`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `use std::fmt::Debug`, `use std::marker::PhantomData`, `use std::convert::{self, TryFrom}`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/issue-112472-multi-generics-suggestion.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ run-rustfix; #[allow(unused)]. Expected diagnostics include: `ERROR expected trait, found enum ParseError`; `HELP constrain the associated type to ParseError`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
