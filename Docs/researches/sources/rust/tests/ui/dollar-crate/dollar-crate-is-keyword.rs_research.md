# Research: sources/rust/tests/ui/dollar-crate/dollar-crate-is-keyword.rs

## Purpose
Exercises parsing of `$crate` as a macro-only keyword-like token outside valid macro contexts. In-file comments add: Avoid having more than one `$crate`-named item in the same module, as even though they error, they still parse as `$crate` and conflict.

## Important APIs/Data Structures
Primary Rust items: `macro_rules! m`, `fn main`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; macros or procedural macros are part of the diagnostic surface.

## Dependencies
Source-level dependencies: mod foo {; use $crate; //~ ERROR imports need to be explicitly named; use $crate as $crate; //~ ERROR expected identifier, found reserved identifier `$crate`.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability.

## Test/Build Signals
Expected diagnostic annotations: ERROR=3. Representative annotations: ERROR: expected identifier, found reserved identifier `$crate`; ERROR: imports need to be explicitly named; ERROR: expected identifier, found reserved identifier `$crate`.
