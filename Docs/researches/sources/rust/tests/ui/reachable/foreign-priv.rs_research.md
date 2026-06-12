# Research: sources/rust/tests/ui/reachable/foreign-priv.rs
## Purpose
This file is a reachability and unreachable-code UI test for `foreign priv`. It uses an auxiliary crate.

## Important APIs/Data Structures
- declares `foo`

## Control Flow
- Primary callable bodies include: `foo`.

## Dependencies
- imports `extern crate foreign_priv_aux;`
- imports `use foreign_priv_aux::{ImplPrivTrait, PubTrait, Wrapper};`
- compiletest directive `//@ aux-build:foreign-priv-aux.rs`
- attribute `#![crate_type = "lib"]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.
- Links to auxiliary build crate(s): `foreign-priv-aux.rs`.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.

## Test/Build Signals
- Directive signal: `//@ aux-build:foreign-priv-aux.rs`
- Directive signal: `//@ build-pass`
- Source size: 12 lines; non-comment Rust tokens are present in this listed file only.
