# Research: sources/rust/tests/ui/did_you_mean/recursion_limit_deref.rs

## Purpose
Exercises a focused parser, resolver, or type-checker did-you-mean diagnostic and its suggestions. In-file comments add: Test that the recursion limit can be changed and that the compiler suggests a fix. In this case, we have a long chain of Deref impls

## Important APIs/Data Structures
Primary Rust items: `macro_rules! link`, `struct Bottom`, `fn main`, `impl Bottom`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks; macros or procedural macros are part of the diagnostic surface.

## Dependencies
Compiletest directives: compile-flags: -Zdeduplicate-diagnostics=yes.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Suggestion ranking can change when name resolution, type inference, or import visibility rules are adjusted.

## Test/Build Signals
Expected diagnostic annotations: ERROR=4. Representative annotations: ERROR: reached the recursion limit finding the struct tail for `K`; ERROR: reached the recursion limit finding the struct tail for `Bottom`; ERROR: reached the recursion limit finding the struct tail for `Bottom`; ERROR: mismatched types. Build/test controls: compile-flags: -Zdeduplicate-diagnostics=yes.
