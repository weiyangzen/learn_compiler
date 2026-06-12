# Research: sources/rust/tests/ui/proc-macro/span-from-proc-macro.rs
## Purpose
This file is a proc-macro UI regression test for `span from proc macro`. It exercises procedural macro token handling.

## Important APIs/Data Structures
- declares `ShouldBeRemoved`
- declares `Kept`
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion.
- Primary callable bodies include: `main`.

## Dependencies
- imports `extern crate span_from_proc_macro;`
- compiletest directive `//@ compile-flags: -Z macro-backtrace`
- compiletest directive `//@ ignore-backends: gcc`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.
- Participates in the proc-macro host/client boundary via `proc_macro` token streams and macro attributes.

## Risks
- Token spacing, span hygiene, raw identifiers, and diagnostic locations can regress without changing normal Rust semantics.

## Test/Build Signals
- Directive signal: `//@ proc-macro: custom-quote.rs`
- Directive signal: `//@ proc-macro: span-from-proc-macro.rs`
- Directive signal: `//@ compile-flags: -Z macro-backtrace`
- Directive signal: `//@ ignore-backends: gcc`
- Inline diagnostic expectation: `#[error_from_attribute] //~ ERROR cannot find type `MissingType``
- Inline diagnostic expectation: `#[derive(ErrorFromDerive)] //~ ERROR cannot find type `OtherMissingType``
- Inline diagnostic expectation: `error_from_bang!(); //~ ERROR mismatched types`
- Inline diagnostic expectation: `other_error_from_bang!(); //~ ERROR cannot find value `my_ident``
- Source size: 18 lines; non-comment Rust tokens are present in this listed file only.
