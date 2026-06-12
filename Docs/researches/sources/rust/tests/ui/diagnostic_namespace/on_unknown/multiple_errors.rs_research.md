# Research: sources/rust/tests/ui/diagnostic_namespace/on_unknown/multiple_errors.rs

## Purpose
Exercises `#[diagnostic::on_unknown]` validation and formatting for unresolved-name diagnostics.

## Important APIs/Data Structures
Primary Rust items: `fn main`. Important attributes: `#[diagnostic::on_unknown( message = "custom message", label = "custom label", note = "custom note" )]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
Source-level dependencies: mod test1 {; use std::vec::{NonExisting, Vec, Whatever}; mod test2 {; use std::{Whatever, vec::NonExisting, vec::Vec, *}; mod test3 {; use std::{; mod test4 {.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: ERROR=4. Representative annotations: ERROR: : custom message; ERROR: : custom message; ERROR: : custom message; ERROR: : custom message.
