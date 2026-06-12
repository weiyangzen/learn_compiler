# Research: sources/rust/tests/ui/proc-macro/test-same-crate.rs
## Purpose
This file is a proc-macro UI regression test for `test same crate`. It exercises procedural macro token handling.

## Important APIs/Data Structures
- procedural macro entrypoint attribute `proc_macro`
- declares `mac`
- declares `t`

## Control Flow
- The file drives behavior through loops/iteration, macro expansion.
- Primary callable bodies include: `mac`, `t`.

## Dependencies
- imports `extern crate proc_macro;`
- imports `use proc_macro::TokenStream;`
- compiletest directive `//@ compile-flags: --test`
- attribute `#![crate_type = "proc-macro"]`
- attribute `#[proc_macro]`
- attribute `#[cfg(test)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.
- Participates in the proc-macro host/client boundary via `proc_macro` token streams and macro attributes.
- Uses conditional compilation, so platform or configuration coverage is part of the integration surface.

## Risks
- Token spacing, span hygiene, raw identifiers, and diagnostic locations can regress without changing normal Rust semantics.

## Test/Build Signals
- Directive signal: `//@ compile-flags: --test`
- Inline diagnostic expectation: `//~^ ERROR can't use a procedural macro from the same crate that defines it`
- Inline diagnostic expectation: `//~| HELP you can define integration tests in a directory named `tests``
- Source size: 16 lines; non-comment Rust tokens are present in this listed file only.
