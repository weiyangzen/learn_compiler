# Research: sources/rust/tests/ui/dollar-crate/dollar-crate-is-keyword-2.rs

## Purpose
Exercises parsing of `$crate` as a macro-only keyword-like token outside valid macro contexts.

## Important APIs/Data Structures
Primary Rust items: `macro_rules! m`, `fn main`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; macros or procedural macros are part of the diagnostic surface.

## Dependencies
Source-level dependencies: mod a {}; use a::$crate; //~ ERROR: `$crate` in paths can only be used in start position; use a::$crate::b; //~ ERROR: `$crate` in paths can only be used in start position.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability.

## Test/Build Signals
Expected diagnostic annotations: ERROR=3, NOTE=5. Representative annotations: ERROR: : `$crate` in paths can only be used in start position; ERROR: : `$crate` in paths can only be used in start position; NOTE: : can only be used in path start position; ERROR: : `$crate` in paths can only be used in start position.
