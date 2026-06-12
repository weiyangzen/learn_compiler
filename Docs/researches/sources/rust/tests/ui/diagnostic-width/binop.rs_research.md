# Research: sources/rust/tests/ui/diagnostic-width/binop.rs

## Purpose
Exercises diagnostic rendering at constrained widths, including wrapping, trimming, labels, tabs, and JSON or human output modes.

## Important APIs/Data Structures
Primary Rust items: `type A`, `type B`, `type C`, `type D`, `fn foo`, `fn bar`, `fn main`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics.

## Dependencies
Compiletest directives: compile-flags: --diagnostic-width=60 -Zwrite-long-types-to-disk=yes.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Output can regress through changes in Unicode width accounting, tab expansion, trimming, or wrapping heuristics.

## Test/Build Signals
Expected diagnostic annotations: ERROR=2. Representative annotations: ERROR: cannot add `(...; ERROR: cannot apply unary operator `!` to type `(.... Build/test controls: compile-flags: --diagnostic-width=60 -Zwrite-long-types-to-disk=yes.
