# Research: sources/rust/tests/ui/proc-macro/signature.rs
## Purpose
This file is a proc-macro UI regression test for `signature`. It exercises procedural macro token handling; contains unsafe/raw-pointer surface.

## Important APIs/Data Structures
- procedural macro entrypoint attribute `proc_macro_derive`
- declares `foo`

## Control Flow
- The file drives behavior through loops/iteration, raw pointer or unsafe operations.
- Primary callable bodies include: `foo`.

## Dependencies
- imports `extern crate proc_macro;`
- attribute `#![crate_type = "proc-macro"]`
- attribute `#![allow(warnings)]`
- attribute `#[proc_macro_derive(A)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.
- Participates in the proc-macro host/client boundary via `proc_macro` token streams and macro attributes.

## Risks
- Token spacing, span hygiene, raw identifiers, and diagnostic locations can regress without changing normal Rust semantics.
- Unsafe/raw-pointer cases rely on exact aliasing, validity, and representation rules; small MIR or optimizer changes may alter diagnostics or behavior.

## Test/Build Signals
- Directive signal: `//@ force-host`
- Directive signal: `//@ no-prefer-dynamic`
- Inline diagnostic expectation: `//~^ ERROR: derive proc macro has incorrect signature`
- Source size: 13 lines; non-comment Rust tokens are present in this listed file only.
