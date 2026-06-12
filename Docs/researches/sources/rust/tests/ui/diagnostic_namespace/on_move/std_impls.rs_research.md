# Research: sources/rust/tests/ui/diagnostic_namespace/on_move/std_impls.rs

## Purpose
Exercises the `#[diagnostic::on_move]` namespace for move diagnostics and malformed attribute handling.

## Important APIs/Data Structures
Primary Rust items: `fn main`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics.

## Dependencies
Compiletest directives: dont-require-annotations: NOTE. Source-level dependencies: use std::fs::File; use std::sync::Arc; use std::rc::Rc.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: ERROR=3, NOTE=5. Representative annotations: ERROR: use of moved value: `file`; NOTE: you can use `File::try_clone` to duplicate a `File` instance; NOTE: this move could be avoided by cloning the original `Arc`, which is inexpensive; ERROR: the type `Arc` does not implement `Copy`.
