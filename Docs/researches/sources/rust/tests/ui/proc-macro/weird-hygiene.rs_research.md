# Research: sources/rust/tests/ui/proc-macro/weird-hygiene.rs
## Purpose
This file is a proc-macro UI regression test for `weird hygiene`. It exercises procedural macro token handling; depends on unstable feature gates. The leading source comment notes: ``other` and `invoke_it` are both macro_rules! macros,`.

## Important APIs/Data Structures
- declares `other`
- declares `call_it`
- declares `inner`
- declares `MyEnum`
- declares `invoke_it`
- declares `main`
- declares `macros`

## Control Flow
- The file drives behavior through main function, loops/iteration, macro expansion.
- Primary callable bodies include: `main`.

## Dependencies
- imports `extern crate weird_hygiene;`
- imports `use weird_hygiene::*;`
- compiletest directive `//@ ignore-backends: gcc`
- attribute `#![feature(stmt_expr_attributes)]`
- attribute `#![feature(proc_macro_hygiene)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.
- Participates in the proc-macro host/client boundary via `proc_macro` token streams and macro attributes.

## Risks
- Token spacing, span hygiene, raw identifiers, and diagnostic locations can regress without changing normal Rust semantics.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Directive signal: `//@ proc-macro: weird-hygiene.rs`
- Directive signal: `//@ ignore-backends: gcc`
- Inline diagnostic expectation: `Value = (stringify!($tokens + hidden_ident), 1).1 //~ ERROR cannot find`
- Inline diagnostic expectation: `hidden_ident //~ ERROR cannot find`
- Source size: 47 lines; non-comment Rust tokens are present in this listed file only.
