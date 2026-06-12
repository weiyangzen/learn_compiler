# Research: sources/rust/tests/ui/diagnostic_namespace/existing_proc_macros.rs

## Purpose
Exercises parsing, validation, and namespace behavior for `#[diagnostic::...]` attributes.

## Important APIs/Data Structures
Primary Rust items: `fn main`. Important attributes: `#[diagnostic]`, `#[diagnostic::on_unimplemented]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; macros or procedural macros are part of the diagnostic surface; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
Compiletest directives: check-pass; proc-macro: proc-macro-helper.rs. Source-level dependencies: extern crate proc_macro_helper; mod test1 {; use proc_macro_helper::diagnostic; mod test2 {; mod diagnostic {.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata. The test depends on auxiliary crate build order and metadata being visible to the downstream test.

## Test/Build Signals
There are no inline `//~` diagnostic annotations in this source; success is inferred from compiletest directives or downstream use. Build/test controls: check-pass.
