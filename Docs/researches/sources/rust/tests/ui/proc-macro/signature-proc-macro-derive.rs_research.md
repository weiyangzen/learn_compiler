# Research: sources/rust/tests/ui/proc-macro/signature-proc-macro-derive.rs
## Purpose
This file is a proc-macro UI regression test for `signature proc macro derive`. It exercises procedural macro token handling.

## Important APIs/Data Structures
- procedural macro entrypoint attribute `proc_macro_derive`
- declares `bad_input`
- declares `bad_output`
- declares `bad_everything`
- declares `too_many`

## Control Flow
- Primary callable bodies include: `bad_input`, `bad_output`, `bad_everything`, `too_many`.

## Dependencies
- imports `extern crate proc_macro;`
- imports `use proc_macro::TokenStream;`
- attribute `#![crate_type = "proc-macro"]`
- attribute `#[proc_macro_derive(Blah)]`
- attribute `#[proc_macro_derive(Bleh)]`
- attribute `#[proc_macro_derive(Bluh)]`
- attribute `#[proc_macro_derive(Blih)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.
- Participates in the proc-macro host/client boundary via `proc_macro` token streams and macro attributes.

## Risks
- Token spacing, span hygiene, raw identifiers, and diagnostic locations can regress without changing normal Rust semantics.

## Test/Build Signals
- Directive signal: `//@ force-host`
- Directive signal: `//@ no-prefer-dynamic`
- Inline diagnostic expectation: `//~^ ERROR derive proc macro has incorrect signature`
- Source size: 30 lines; non-comment Rust tokens are present in this listed file only.
