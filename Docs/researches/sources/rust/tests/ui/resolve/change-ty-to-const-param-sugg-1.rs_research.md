# Research: sources/rust/tests/ui/resolve/change-ty-to-const-param-sugg-1.rs

## Purpose
This negative UI test covers Rust name resolution for `change ty to const param sugg 1`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `Tagged`, enum `Tag`, struct `Options`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 24 physical lines, 19 nonblank lines, 4 attribute/directive-style Rust attribute lines, and 4 inline diagnostic marker lines. Representative code fragments: `#![feature(adt_const_params)]`; `#![allow(incomplete_features)]`; `use std::marker::ConstParamTy;`; `struct Tagged<T: Tag, O: Options>;`; `#[derive(PartialEq, Eq, ConstParamTy)]`; `enum Tag {`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `use std::marker::ConstParamTy`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/change-ty-to-const-param-sugg-1.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 3 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #![feature(adt_const_params)]; #![allow(incomplete_features)]. Expected diagnostics include: `ERROR expected trait, found enum Tag`; `HELP you might have meant to write a const parameter here`; `ERROR expected trait, found struct Options`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
