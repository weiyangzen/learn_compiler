# Research: sources/rust/tests/ui/proc-macro/visibility-path.rs
## Purpose
This file is a proc-macro UI regression test for `visibility path`. It exercises procedural macro token handling. The leading source comment notes: `Proc macro defined with `pub(path)` doesn't ICEs due to resolving the `path` (issue #68921).`.

## Important APIs/Data Structures
- procedural macro entrypoint attribute `proc_macro`
- declares `outer`
- declares `inner`

## Control Flow
- Primary callable bodies include: `outer`, `inner`.

## Dependencies
- imports `extern crate proc_macro;`
- imports `use proc_macro::*;`
- attribute `#![crate_type = "proc-macro"]`
- attribute `#[proc_macro]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.
- Participates in the proc-macro host/client boundary via `proc_macro` token streams and macro attributes.

## Risks
- Token spacing, span hygiene, raw identifiers, and diagnostic locations can regress without changing normal Rust semantics.

## Test/Build Signals
- Directive signal: `//@ force-host`
- Directive signal: `//@ no-prefer-dynamic`
- Inline diagnostic expectation: `//~^ ERROR functions tagged with `#[proc_macro]` must be `pub``
- Inline diagnostic expectation: `//~^ ERROR functions tagged with `#[proc_macro]` must currently reside in the root`
- Source size: 25 lines; non-comment Rust tokens are present in this listed file only.
