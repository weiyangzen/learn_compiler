# Research: sources/rust/tests/ui/proc-macro/reserved-macro-names.rs
## Purpose
This file is a proc-macro UI regression test for `reserved macro names`. It exercises procedural macro token handling.

## Important APIs/Data Structures
- procedural macro entrypoint attribute `proc_macro_attribute`
- declares `cfg`
- declares `cfg_attr`

## Control Flow
- Primary callable bodies include: `cfg`, `cfg_attr`.

## Dependencies
- imports `extern crate proc_macro;`
- imports `use proc_macro::*;`
- attribute `#![crate_type = "proc-macro"]`
- attribute `#[proc_macro_attribute]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.
- Participates in the proc-macro host/client boundary via `proc_macro` token streams and macro attributes.
- Uses conditional compilation, so platform or configuration coverage is part of the integration surface.

## Risks
- Token spacing, span hygiene, raw identifiers, and diagnostic locations can regress without changing normal Rust semantics.

## Test/Build Signals
- Directive signal: `//@ force-host`
- Directive signal: `//@ no-prefer-dynamic`
- Inline diagnostic expectation: `//~^ ERROR name `cfg` is reserved in attribute namespace`
- Inline diagnostic expectation: `//~^ ERROR name `cfg_attr` is reserved in attribute namespace`
- Source size: 19 lines; non-comment Rust tokens are present in this listed file only.
